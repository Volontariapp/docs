# C3 - Asynchronous Patterns and Flows

This document describes the core machinery of Volontariapp. If you only learn one concept of the platform, learn this one: **never block an HTTP request with a long-running task.**

## 1. The Transactional Outbox Pattern (the "dual write problem")

In a distributed architecture, what happens if a microservice saves an event in PostgreSQL, then tries to publish a message to Redis, and Redis crashes at that exact moment? The message is lost and the system becomes inconsistent.

**Solution: ACID transaction plus outbox.**
1. The microservice receives a request (over gRPC from the API Gateway).
2. It opens an SQL transaction.
3. It inserts the business data (for example `INSERT INTO events`).
4. In **the same transaction**, it inserts a "ticket" into the `jobs_outbox` table (status `PENDING`), or an event into `event_queue`.
5. It commits the transaction.
If PostgreSQL fails, nothing is written. If the commit succeeds, both rows are guaranteed to be written. The microservice then answers "OK" to the gateway.

**The outbox runner**:
A lightweight process (`outbox-runners`) runs in a loop (pull).
It polls the `jobs_outbox` table (`SELECT ... FOR UPDATE SKIP LOCKED` to avoid collisions between several pods). When it finds a `PENDING` job, it pushes it to a Redis queue (BullMQ). It does the same for `event_queue` rows, which it publishes to Redis Streams.

## 2. Full Job Lifecycle and the SQL Trigger

What happens to the job once it is in Redis? Here is the end-to-end flow (the *audit loop*):

```mermaid
sequenceDiagram
    autonumber
    participant API as API microservice
    participant DB_OUT as DB (jobs_outbox)
    participant OB_RUN as Outbox runner
    participant REDIS_Q as BullMQ (Redis)
    participant WORKER as Workers runner
    participant DB_AUD as DB (job_audit / event_queue)
    participant REDIS_S as Redis Stream
    participant PP as Post-processor (common)

    API->>DB_OUT: 1. Business INSERT + INSERT job PENDING (ACID transaction)
    OB_RUN->>DB_OUT: 2. Pull PENDING jobs (FOR UPDATE SKIP LOCKED)
    OB_RUN->>REDIS_Q: 3. Push to the BullMQ queue (target column)

    Note over WORKER,DB_AUD: Worker execution and SQL trigger
    REDIS_Q->>WORKER: 4. Consume the job
    WORKER->>DB_AUD: 5. job_audit: PROCESSING, then COMPLETED or FAILED
    DB_AUD-->>DB_AUD: 6. Trigger notify_job_audit_status_change: INSERT into event_queue

    OB_RUN->>DB_AUD: 7. Pull the audit event from event_queue
    OB_RUN->>REDIS_S: 8. Push to the stream named in target_services (for example event:job:outbox:success)

    REDIS_S->>PP: 9. The common post-processor listens to the stream
    alt COMPLETED
        PP->>DB_OUT: 10. DELETE the job from jobs_outbox + feedback to ws:jobs-outbox-success
    else FAILED
        PP->>DB_OUT: 10. jobs_outbox.status PENDING to FAILED + feedback to ws:jobs-outbox-failure
    end
```

With this loop, a job is only deleted from its source database once it has been fully processed and audited. `BaseWorker` (`@volontariapp/workers`) also checks `job_audit` before execution: a job that is already `COMPLETED` is not run again (idempotency guard).

> [!WARNING]
> **Known bug (to fix in `@volontariapp/post-processors`, still present on `main` on 2026-12-02)**: the trigger emits events of type `<domain>:job:outbox:failure`, but `JobOutboxFailedPostProcessor` (`packages/post-processors/src/common/job-outbox-failed.post-processor.ts`) only handles `job.outbox.failed` or types ending in `:job:outbox:failed`. No override of this filter was found in `post-processors-runner`. Job failures are therefore not handled: the job stays `PENDING` in `jobs_outbox` and no failure feedback is emitted.

### Tables and SQL triggers

The 3 tables below exist in every microservice PostgreSQL database. They are created by the common migrations (`src/migrations/common/`), kept in sync across services by the `meta` CLI (`yarn meta sync-migrations`). The statuses of `jobs_outbox` and `event_queue` follow the `OutboxStatus` enum (`@volontariapp/database`); those of `job_audit` follow `JobAuditStatus`.

#### 1. Table `jobs_outbox` (temporary storage of the task)
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | `uuid` (PK) | Unique identifier generated on insert |
| `type` | `varchar(100)` | Job type from `JobMessagingType` (for example `post.publish_post`) |
| `emitter` | `varchar(100)` | Name of the emitting microservice (for example `ms-event`) |
| `emitterId` | `uuid` | Identifier of the initiator |
| `target` | `varchar(100)` | Name of the target BullMQ queue (for example `events-queue`) |
| `payload` | `jsonb` | Data needed to run the task |
| `scheduled_at` | `timestamp` | Requested execution date |
| `status` | `varchar(20)` | `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED` |
| `attempts` | `integer` | Number of dispatch attempts |
| `lastError` | `text` | Last dispatch error |
| `traceId` | `uuid` | Trace identifier |
| `created_at` / `updated_at` | `timestamp` | Timestamps |

#### 2. Table `job_audit` (execution tracking and history)
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | `uuid` (PK) | Unique audit identifier |
| `job_id` | `varchar(100)` (unique) | Reference to `jobs_outbox.id` |
| `job_type` | `varchar(255)` | Job type |
| `status` | `varchar(20)` | `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED` |
| `worker_id` | `varchar(100)` | Worker that took the job |
| `emitter` | `varchar(100)` | Microservice that emitted the job (used as the prefix of the return stream) |
| `current_attempt` | `integer` | Current attempt |
| `result_payload` | `jsonb` | Handler result (including `originalPayload`) |
| `error_message` / `error_stack` | `text` | Error when `FAILED` |
| `started_at` / `finished_at` | `timestamp` | Start and end of execution |
| `created_at` / `updated_at` | `timestamp` | Timestamps |

#### 3. Table `event_queue` (distributed events to propagate)
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | `uuid` (PK) | Unique event identifier |
| `type` | `varchar(100)` | Type from `EventMessagingType` (for example `event.created`) |
| `emitter` | `varchar(100)` | Emitting microservice |
| `emitterId` | `uuid` | Initiator of the event |
| `target_services` | `varchar[]` | Target Redis streams (for example `['event:created']`), values of the `Streams` enum (`@volontariapp/shared`) |
| `payload` | `jsonb` | Event payload |
| `version` | `integer` | Event schema version |
| `status` | `varchar(20)` | `PENDING`, `PROCESSING`, `COMPLETED`, `FAILED` |
| `attempts` / `lastError` | `integer` / `text` | Publication attempt tracking |
| `correlation_id` | `uuid` | Correlation (scatter-gather) |
| `traceId` | `uuid` | Trace identifier |
| `processed_at` | `timestamp` | Publication date |
| `created_at` / `updated_at` | `timestamp` | Timestamps |

#### The automatic SQL trigger (`job_audit_status_trigger`)

Current version (common migration `FixJobAuditStatusTriggerEmitterIdSafe1792000000000`): when `job_id` is not a UUID, `emitterId` falls back to a generated UUID instead of failing the cast.

```sql
CREATE OR REPLACE FUNCTION notify_job_audit_status_change()
RETURNS TRIGGER AS $$
DECLARE
  stream_prefix text;
  event_type text;
  v_emitter_id uuid;
BEGIN
  stream_prefix := replace(NEW.emitter, 'ms-', '');
  v_emitter_id := COALESCE(
    CASE
      WHEN NEW.job_id ~ '^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$'
      THEN NEW.job_id::uuid
      ELSE NULL
    END,
    uuid_generate_v4()
  );
  IF NEW.status = 'COMPLETED' THEN
    event_type := stream_prefix || ':job:outbox:success';
    INSERT INTO event_queue (type, emitter, "emitterId", payload, version, updated_at, target_services)
    VALUES (
      event_type,
      NEW.emitter,
      v_emitter_id,
      jsonb_build_object('before', to_jsonb(OLD), 'after', to_jsonb(NEW)),
      1,
      now(),
      ARRAY[event_type]
    );
  ELSIF NEW.status = 'FAILED' THEN
    event_type := stream_prefix || ':job:outbox:failure';
    INSERT INTO event_queue (type, emitter, "emitterId", payload, version, updated_at, target_services)
    VALUES (
      event_type,
      NEW.emitter,
      v_emitter_id,
      jsonb_build_object('before', to_jsonb(OLD), 'after', to_jsonb(NEW)),
      1,
      now(),
      ARRAY[event_type]
    );
  END IF;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER job_audit_status_trigger
AFTER UPDATE OF status ON job_audit
FOR EACH ROW
EXECUTE FUNCTION notify_job_audit_status_change();
```

For a job emitted by `ms-event`, the event type and the target stream are therefore `event:job:outbox:success` or `event:job:outbox:failure` (`Streams` enum: `EVENT_JOB_OUTBOX_SUCCESS`, `EVENT_JOB_OUTBOX_FAILURE`).


---

## 3. The Scatter-Gather Pattern (example: creating an event)

When a user taps "Create event", the frontend shows a "pending" state (spinner). It only gets the green light (over WebSocket) once every sub-task has been completed by the backend.

This is **scatter-gather**.

1. **Scatter**: `ms-event` creates the event and publishes a message on the `event:created` stream.
2. Several independent post-processors listen to this stream in parallel:
   - `post-processor-event` geocodes the address (OpenStreetMap geocoding strategy, when geocoding is enabled).
   - `post-processor-social` creates the event in the Neo4j graph.
3. Each processor publishes its own result on the feedback stream (`ws:event-created-feedback`) with the same **correlation ID**.
4. **Gather**: `ws-service` listens to these feedback messages. It knows from configuration (`scatterGather.aggregations` in `ws-service/config/default.config.json`) that it must wait for **2 responses** for this ID: for the `event.created` trigger, `GEOCODED_SUCCESS` and `SOCIAL_EVENT_CREATED`.
   - It stores the aggregation state in the `gather_state` PostgreSQL table of `ws-service` through `GatherStateService` (columns `trigger_event` and `gather_events_state` as `jsonb`, one entry per expected response). There is no Redis counter.
   - A reaper (`GatherReaperService`) runs every 10 seconds and marks as `FAILED` any expected response still pending after 60 seconds, which completes the gather as a failure.
   - Once all expected responses have arrived successfully, it sends the success WebSocket notification (`event.creation_successfull`, done state) to the frontend.

### What about errors? (saga handling)

What happens if the Neo4j creation (`ms-social`) succeeds but geocoding (`ms-event`) fails (for example address not found or timeout)?

1. The geocoding post-processor publishes a failure response (`EVENT_GEOCODING_FAILED`) on the feedback stream.
2. `ws-service` gathers the feedback, sees the failure (or the 60 second timeout) and notifies the WebSocket client with the error (`event.creation_failed`).
3. `post-processor-event` also listens to the feedback stream (`ws:event-created-feedback`) and, for an `event.creation_failed` message, sets the event's `saga_status` to `CANCEL`.

No post-processor that removes the social graph node on `event.creation_failed` was found in `post-processors-runner`: `post-processor-social` handles `event.created` and `event.deleted` only, so a social node is removed when the event is deleted, not when its creation saga fails.

> [!TIP]
> **Why does ws-service listen to the streams directly?**
> Rather than forcing each microservice to call the gateway or ws-service over HTTP to say "my job is done", the platform uses a pure event-driven approach. `ws-service` is autonomous and passive: it observes the event bus and informs the client, bypassing the API Gateway.

---

## 4. Concrete Flows Built on These Patterns

The patterns above are reused as-is by the platform's features. Each folder details its flow end to end.

| Feature | What the flow uses | Documentation |
| :--- | :--- | :--- |
| File storage | Scan job (`storage.scan_file`) and purge job (`storage.cleanup_files`) run by `worker-storage`, events `storage:file_scanned` / `storage:file_rejected` / `storage:attachment_rejected`, attachment confirmed by the entity's creation event (`post-processor-storage`) | [File storage](../stockage-fichiers/README.md) |
| Personalized ranking | Jobs `COMPUTE_USER_RANKING`, `COMPUTE_USER_FEED` and `FANOUT_RANKING` consumed by `worker-ranking`, triggers by `post-processor-ranking`. When a computation job completes, the generic job success feedback (`ws:jobs-outbox-success`) is mapped to `ranking.ready` (`@volontariapp/messaging`) and pushed to the user by `ws-service` | [Personalized ranking](../matching/README.md) |
| Badges | A business event consumed by `post-processor-user`, which evaluates the rules and writes `user.badge_awarded` in the same transaction | [Badges](../badges/README.md) |
| Account deletion | Fan-out of `user.deleted` to one stream per domain (`user:deleted:storage`, `user:deleted:ranking`, and so on) and gather in `ws-service` | [Account deletion](../suppression-compte/README.md), [Stream fan-out](../post-processors/01-fan-out-streams-user-deleted.md) |
