# 06 - Asynchronous Flow

The flow reuses the existing credit pipeline (see [01](01-etat-des-lieux.md)) and the architecture pattern documented in [C3](../architecture/C3-Async-Patterns-And-Flows.md): transactional outbox, Redis Streams, post-processor, WebSocket.

## 1. Sequence

```mermaid
sequenceDiagram
  autonumber
  participant Org as Creator (nativapp)
  participant GW as api-gateway
  participant MSo as ms-social
  participant MEv as ms-event
  participant RS as Redis event:finished
  participant PP as post-processor-user
  participant MU as ms-user (PostgreSQL)
  participant WS as ws-service

  Org->>GW: marks attendees present
  GW->>MSo: SetEventAttendance
  Org->>GW: PATCH /events/:id/state FINISHED
  GW->>MEv: ChangeEventState
  MEv->>MEv: UPDATE state + outbox event.finished (same transaction)
  MEv-->>RS: outbox runner publishes
  RS->>PP: event.finished
  PP->>MSo: confirmed attendees ordered by registeredAt
  PP->>PP: pure formula computation
  loop one credit per user
    PP->>MU: INSERT orIgnore + increment + outbox user.impact_score_credited
  end
  MU-->>WS: stream USER_IMPACT_SCORE_CREDITED
  WS-->>Org: toast
```

## 2. Steps

1. **Check-in**: see [05](05-modele-de-donnees-et-checkin.md). Occurs prior to transitioning to `FINISHED` and is locked upon transition.
2. **Enriched `event.finished`**: the legacy payload contains `{eventId, eventType, awardedImpactScore}` (`postgres-event.repository.ts:300-304`). `startAt`, `endAt`, `maxParticipants`, and `organizerId` are added so consumers can compute values without calling back into `ms-event`. `awardedImpactScore` is retained for legacy compatibility.
3. **Computation**: pure function `computeEventScoring({ attendees, startAt, endAt, maxParticipants })` returning `{ formulaVersion, pool, organizerPoints, participants: [{ userId, rank, points }] }`. No database reads or writes: straightforward to test via TDD. Shared with `nativapp` for client-side estimation (see [08](08-impacts-nativapp.md)).
4. **Idempotent credit**: `ImpactScoreCrediter` (`impact-score-crediter.service.ts:42-123`) keeps its underlying structure: `INSERT ... orIgnore` into `impact_score_credits`, `increment` on `total_impact_score`, outbox row `user.impact_score_credited`, encapsulated in one transaction per user. It credits differentiated amounts per user and includes the creator.
5. **Notification**: unchanged in `ws-service`. The payload `{userId, eventId, scoreIncrement}` provides sufficient data for the toast notification; it can optionally accept `role` and `rank` in future iterations.

## 3. Idempotency and Recovery

| Failure Scenario | Expected Behavior |
| :--- | :--- |
| Replay of `event.finished` | Ledger ignores already credited `(event_id, user_id)` pairs. Identical calculation, same point values, zero duplicates. |
| Crash midway through loop | Completed credits persist safely; message is redelivered; loop resumes for remaining pending credits. |
| Check-in altered between replayed runs | Must be prevented: locked upon reaching `FINISHED`. The lock is not yet enforced in `ms-social` (open decision, [05](05-modele-de-donnees-et-checkin.md)). |
| Poison pill | Route to DLQ, see `volontariapp-async-remediation`. |

> [!IMPORTANT]
> The computation must read confirmed attendees in a strictly deterministic order (`registeredAt` ascending, then `userId` ascending). Otherwise a redelivery might assign different ranks and credit mismatched amounts to remaining users.

## 4. Attendee Pagination

`ImpactScoreCrediter` already reads attendees in pages via `getAllEventParticipantIds`. Computation requires **all** confirmed attendees upfront (to resolve `N` and `S`). For events between 200 and 5,000 attendees, this easily fits in RAM, but the form capacity ceiling (5,000) represents the upper bound to validate against.

## 5. Legacy Events

Events lacking `scoring_version` follow legacy logic: flat credit of `awardedImpactScore` across all registered participants, with zero creator bonus. An event created prior to deployment but finished afterward is treated as legacy. This prevents altering rules mid-flight for an event whose organizer promised an explicit point value.

## 6. Why Computation Does Not Live in `ms-event`

The formula requires validated attendance and registration order, both stored in `ms-social`. Computing inside `ms-event` would necessitate a synchronous gRPC round-trip within the state transition transaction. The asynchronous consumer (`post-processor-user`) already owns the client to `ms-social` and the credit ledger in `ms-user`.
