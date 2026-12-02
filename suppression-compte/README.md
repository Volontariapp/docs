# Account Deletion: Events, Organizer and Participants

> [!NOTE]
> **Status: design proposal, nothing is implemented (re-checked on 2026-12-02: `post-processor-event` still calls `deleteAllByOrganizerWithEventDeleted`, and no organizer transfer was found in `messaging`, `domain-event` or `domain-social`).** The two-step account deletion itself (`PENDING_DELETION`, fan-out of `user.deleted`, gather) is implemented: see the `volontariapp-user-account-deletion` skill and [Stream fan-out](../post-processors/01-fan-out-streams-user-deleted.md). The rules in section 3 come from the Lead Dev. The facts in section 2 are verified in the code (`file:line` references). The points in section 4 are open questions, with a recommendation when there is one.

---

## 1. Context

Two topics meet here:

1. **Crediting the impact score** at the end of an event (`ImpactScoreCrediter`, table `impact_score_credits`) fails on a foreign key if a participant no longer exists in `users`.
2. **What happens to events** when their organizer deletes their account: today they disappear, even when they have participants.

The Lead Dev proposes a simple rule for both cases (section 3).

---

## 2. Current behavior (verified facts)

| Case | Behavior today | Source |
| :--- | :--- | :--- |
| **Organizer deletes their account, `ms-event` side** | All their events are deleted, regardless of participants, and `event.deleted` is re-emitted for each one. | `UserDeletedPostProcessor` (`post-processor-event/src/post-processors/user-deleted.post-processor.ts`) calls `deleteAllByOrganizerWithEventDeleted` (`domain-event/src/repositories/postgres-event.repository.ts`) |
| **Organizer deletes their account, `ms-social` side** | The `SocialEvent` nodes they created (`CREATED` relationship) are deleted with `DETACH DELETE`, which also removes the `PARTICIPATE` relationships of these events. | `purgeUser`, `domain-social/src/repositories/neo4j-social-user.repository.ts:44-56` |
| **Participant deletes their account** | Their `SocialUser` node is deleted with `DETACH DELETE`, so their `PARTICIPATE` and `WISH_TO_PARTICIPATE` relationships disappear. The participant/event link is therefore already cut in `ms-social`. | same `purgeUser` function, relationship types in `neo4j-participation.repository.ts:99,145` |
| **`currentParticipants` counter** | Declared on the event, but no write site found in `ms-event`, `ms-social`, `post-processors-runner`, `domain-event` and `domain-social`. Not determined for the other roots (`ws-service`, outbox and worker runners, `nativapp`). | `domain-event/src/entities/event.entity.ts:20` |
| **When the `users` row disappears** | Only at the end of the `user.deleted` gather, so after the other services have purged. | `volontariapp-user-account-deletion` skill, rule on `finalizeDeletion` (not re-read in the code for this document) |

### Consequence for the score credit

Since a deleted participant is removed from `ms-social` before their `users` row is deleted, they should no longer appear in the participant list read by `pp-user`. The foreign key failure remains possible in a **race window**: `pp-user` reads the participant list, then the `users` row is deleted before the credit transaction.

In that case, the transaction fails, the message is retried and then goes to the DLQ. Participants listed before the failing one are already credited (each participant has its own transaction); those listed after are not. `BadgeEvaluator` behaves the same way, because its `badge_progress_events` deduplication insert also has a foreign key to `users`.

---

## 3. Proposed rules

| # | Situation | Rule |
| :--- | :--- | :--- |
| R1 | A **participant** deletes their account | Only the link between them and the event is cut in `ms-social`. The event goes on. |
| R2 | The **organizer** deletes their account and **no other participant** is registered | The event is deleted (current behavior). |
| R3 | The **organizer** deletes their account and **at least one other participant** is registered | A new organizer is elected among these participants. The event is kept. |

R1 already holds in `ms-social` (section 2). It remains to confirm that no other trace of the participant is left on the `ms-event` side.

R2 and R3 change the current behavior: today the event is deleted in every case.

---

## 4. Points to settle before implementing

### 4.1 Who decides, and in which order

`ms-social` owns the participant list, `ms-event` owns `organizer_id`. The `user.deleted` consumers (`post-processor-event`, `-social`, `-post`, `-storage`) run in parallel and independently.

Today `purgeUser` deletes the `SocialEvent` nodes created by the user and removes their participations. If this processor runs before the election has taken place, the participants to elect no longer exist. The social purge must therefore be changed **at the same time** as `ms-event`, otherwise R3 is impossible.

Two options:

- **A.** `ms-social` elects (it has the list), repoints the `CREATED` relationship to the new organizer, then emits an event that `ms-event` consumes to update `organizer_id`.
- **B.** `ms-event` asks `ms-social` for the list over gRPC, elects, then asks `ms-social` to repoint `CREATED`.

Recommendation: **A**, because the data needed is local to `ms-social` and it avoids a synchronous call from a post-processor. To be validated.

### 4.2 Random or deterministic election

A random draw cannot be replayed. If processing fails halfway (retry, DLQ), a second pass may pick another person, and `organizer_id` (`ms-event`) diverges from the `CREATED` relationship (`ms-social`).

Recommendation: a **deterministic** rule, for example the participant registered the longest, with the identifier as a tie-breaker. Otherwise, persist the choice before acting and read it back on replay.

### 4.3 Candidate eligibility

A participant who is themselves in `PENDING_DELETION` must be excluded, otherwise the event changes organizer and then the new one leaves in turn. The status comes from `ms-user`, so a call or an execution order that guarantees it is needed.

### 4.4 Is the organizer a participant?

Not determined. At creation, the code creates the `CREATED` relationship (`neo4j-participation.repository.ts:58,78`) and the `PARTICIPATE` relationship is created separately (`:99`). The rule "no participant other than themselves" assumes we know whether the organizer is also counted among the participants.

### 4.5 Rights and consent of the new organizer

The new organizer inherits organizer rights (changing the state, editing the event). Product decision: notify them over WebSocket, whether to let them refuse, and how to elect again if they refuse.

### 4.6 Finished or cancelled events

Deleting a `FINISHED` event does not cancel the badges or the score already credited, since they live in `ms-user`, but it loses the history. To be discussed: keep `FINISHED` and `CANCELLED` events with an anonymized organizer instead of deleting them.

### 4.7 `currentParticipants`

No write site found (section 2). Do not use it to decide that there is "no other participant": use the `ms-social` list.

### 4.8 Organizer badge

`EVENT_HOST_COUNT_1` is awarded when the event is created. The new organizer does not receive it. To be confirmed.

---

## 5. Link with the impact score credit

R1 narrows the race window but does not remove it, because deleting the `users` row and reading the participant list are not atomic.

Possible mitigation, not implemented: in `ImpactScoreCrediter` (and `BadgeEvaluator`), treat the foreign key error (`23503`) on a participant as "user deleted": log a `warn`, move on to the next one, and do not fail the event. It needs a dedicated test.

---

## 6. Suggested implementation plan (not committed)

1. Settle 4.1 to 4.4 with the team.
2. Contracts: a new organizer transfer event in `npm-packages/packages/messaging`, and changes in `domain-social` and `domain-event`. STOP rule: publication by CI before touching the services.
3. `ms-social`: adapt `purgeUser` so it no longer deletes the events to transfer.
4. `ms-event` / `post-processor-event`: replace `deleteAllByOrganizerWithEventDeleted` with the R2/R3 rule.
5. Tests: replayable election, organizer alone, organizer with participants, participant being deleted.
6. `nativapp`: message to the new organizer.
