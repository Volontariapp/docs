# Stream Fan-Out: The Case of `user.deleted`

> [!NOTE]
> **Status: Open Decision.** This document records an architectural design evaluation (2026-10-12). It examines live codebase behavior and compares two alternative design paradigms. No code changes are currently mandated.

## 1. Current Behavior (Verified in Code)

### Emission

`requestDeletionWithUserDeleted(id)` in `npm-packages/packages/domain-user/src/repositories/postgres-user.repository.ts:90-127` executes the following within an atomic transaction:

1. Transitions user status to `PENDING_DELETION` and sets `deletionRequestedAt`.
2. Creates an `EventQueueEntity` of type `UserEventMessagingType.USER_DELETED` (`emitter: 'ms-user'`, payload `{ id, role }`).
3. Inserts into `event_queue` declaring 6 target streams in `targetServices`: `Streams.USER_DELETED`, `SOCIAL_USER`, `USER_DELETED_POST`, `USER_DELETED_EVENT`, `USER_DELETED_STORAGE`, and `USER_DELETED_RANKING` (added with `ms-ranking`, verified 2026-10-28).

If the user is already `PENDING_DELETION`, no duplicate write occurs.

### Dispatch to Redis

`npm-packages/packages/outbox/src/pushers/event-queue.pusher.ts:73-101` iterates over `targetServices` and executes `XADD` for the same payload into each stream (`getEventStreamName(targetService)`), in a single pipeline, with `MAXLEN ~ 10000`. One business event produces **6 discrete stream messages**, one per destination stream.

### Consumption

| Stream (`Streams`) | Consumer | Group |
| :--- | :--- | :--- |
| `user:deleted:post` | `post-processor-post/.../user-deleted.post-processor.ts` | `PostUserDeletedPostProcessors` |
| `user:deleted:event` | `post-processor-event/.../user-deleted.post-processor.ts` | Standard group |
| `social:user` | `post-processor-social/.../users/user-deleted.post-processor.ts` | Standard group |
| `user:deleted:storage` | `post-processor-storage/.../user-deleted.post-processor.ts` | Standard group |
| `user:deleted:ranking` | `post-processor-ranking/.../users/` | `RankingUserDeletedPostProcessors` |
| `user:deleted` | `ws-service/.../ws-user-deleted.options.ts` | Standard group |

Each post-processor extends `BatchPostProcessor`, filters via `shouldProcess` on `USER_DELETED`, executes its domain purge logic, then writes a `USER_<DOMAIN>_DELETED` event (or `_DELETION_FAILED` on persistent error) to its local `event_queue`, targeting `Streams.WS_USER_DELETED_FEEDBACK`. `ws-service` aggregates these responses (Scatter-Gather).

The `ws-service` gather definition (`config/default.config.json`, trigger `user.deleted`) currently tracks `USER_SOCIAL_DELETED`, `USER_POST_DELETED`, `USER_EVENT_DELETED`, and `USER_STORAGE_DELETED`; ranking domain feedback is pending integration (ticket RK-16).

## 2. Analysis: 1:1 Stream-to-Consumer Mapping

Each stream currently serves only one consumer group. The consumer group effectively behaves as a 1:1 queue. 1:N fan-out is **emulated on the producer side** (6 `XADD` invocations) rather than delegated to Redis Streams native pub/sub mechanics (1 `XADD` with N independent consumer groups).

Naming conventions also exhibit variance: `user:deleted:post`, `user:deleted:event`, and `user:deleted:storage` follow domain suffixes; `social:user` is a generic stream multiplexing multiple user events; and `user:deleted` is consumed by `ws-service`.

## 3. Comparing the Two Architecture Patterns

| | Current: N Dedicated Streams | Alternative: 1 Shared Stream, N Consumer Groups |
| :--- | :--- | :--- |
| Redis Write Load | N `XADD` calls per event | 1 `XADD` call |
| Fan-Out Mechanics | Producer specifies `targetServices` | Handled natively by Redis consumer groups |
| Adding a Consumer | Edit `domain-user` (enum `Streams` + `targetServices`), STOP rule, changeset, CI release | Register new consumer group; zero producer updates |
| Coupling | Producer explicitly knows consumers | Producer is decoupled from consumers |
| DLQ Topology | `<stream>-dlq` per destination stream | Must be explicitly namespaced per consumer group |
| Trimming (`MAXLEN`) | Isolated per stream | Shared: lagging consumer group risks missing trimmed entries |

Plausible motivations for the current pattern: isolated DLQs per domain consumer, decoupled stream trimming, and explicit routing.

## 4. Dead Letter Queue (DLQ) Mechanics

DLQ stream naming is derived from the source stream: `retryHelper.getDlqStreamName(this.options.streamName)` (`npm-packages/packages/post-processors/src/core/processors/base.post-processor.ts:565`).

**A single shared DLQ across multiple consumers is an anti-pattern.** DLQ messages cannot be fanned out: a message enters the DLQ because **one specific consumer group** failed processing, while others may have processed it successfully. If multiple consumer groups read a shared DLQ, consumers would reprocess messages that failed in an unrelated domain.

Under a shared stream model, DLQs must be partitioned **per consumer group** (e.g. `<stream>-dlq:<groupName>`), which requires updating the `@volontariapp/post-processors` core package.

Furthermore, DLQs are currently not auto-replayed (requiring manual remediation as documented in `volontariapp-async-remediation`).

## 5. Migration Checklist

- Inspect `social:user` to document all multiplexed events and consumers.
- Standardize consumer group naming conventions across `event`, `social`, `storage`, and `ws-service`.
- Evaluate `MAXLEN ~ 10000` trimming risks on shared streams under high load.
- Ensure rollout compatibility during independent producer/consumer deployments (STOP rule, CI publication).

## 6. Recommendation

Retain the current dedicated stream pattern for `user.deleted` while operational stability is maintained. Address ecosystem-wide stream fan-out patterns via a formal ADR before applying refactors.

## 7. Open Decisions

- [ ] Unified stream with multiple consumer groups vs. dedicated per-consumer streams?
- [ ] DLQ naming format under shared streams (group-namespaced DLQs).
- [ ] Standardized stream naming conventions (`social:user` consolidation).
