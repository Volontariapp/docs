# 05 - Data Model and Check-in

Data model as implemented in the open PRs (see [07](07-contrats-et-impacts-par-repo.md)). The state prior to these PRs is documented in [01](01-etat-des-lieux.md).

## 1. Registration: Order and Attendance (ms-social, Neo4j)

The existing relationship `(:SocialUser)-[:PARTICIPATE]->(:SocialEvent)` contains no properties (`neo4j-participation.repository.ts:89-98`). The following properties are added:

| Property | Type | Role |
| :--- | :--- | :--- |
| `registeredAt` | datetime | Assigned on relationship creation. Used to sequence confirmed attendees. |
| `checkedInAt` | datetime, nullable | Set when creator marks participant present. Null while unverified. |

Rules:

- `createParticipation` uses `MERGE ... ON CREATE SET r.registeredAt = datetime()`. Replaying a `MERGE` does not overwrite the original timestamp.
- Deregistration deletes the relationship (`deleteParticipation`, lines `100-108`), so re-registering receives a fresh timestamp and moves to the end of the line. This is intentional: participants cannot hold a position.
- Existing relationships lack `registeredAt`. For events incomplete at deployment time, an initial fallback timestamp is assigned (e.g. migration timestamp) with stable tie-breaking on `userId`.
- Reading ordered attendees uses a new query (`MATCH ... WHERE r.checkedInAt IS NOT NULL RETURN u.userId, r.registeredAt ORDER BY r.registeredAt ASC, u.userId ASC`) with stable pagination. The legacy query (`getEventParticipants`, `197-211`) lacks ordering.
- An index on `registeredAt` is only beneficial if events reach massive scale. Benchmark before creating one.

## 2. Check-in

| Dimension | Decision |
| :--- | :--- |
| Actor | Creator (`organizerId`) or system admin. Access control lives in `ms-social` (`EventOrganizerPolicy`, `ms-social` PR #55). Creator verification currently iterates through events created by the user; a direct `isEventCreator` helper in `domain-social` is delivered by the ceiling fix `npm-packages` PR. |
| Window | From `IN_PROGRESS` until transition to `FINISHED`. |
| Locking | Target: upon reaching `FINISHED`, further changes are locked, fixing `N` and ranks definitively. **Not currently enforced in `ms-social`**, which does not track event lifecycle status: lock must be placed in `ms-event` or mirrored via event state in `ms-social` (open decision, [10](10-plan-de-livraison-et-risques.md)). |
| Operation | Batch RPC: `SetEventAttendance(eventId, userIds[] checked, userIds[] unchecked)`, idempotent. |
| Validation | Only users with an active `PARTICIPATE` relationship can be marked present. |

## 3. Credit Ledger (ms-user, PostgreSQL)

`impact_score_credits` currently uses composite key `(event_id, user_id)` alongside `score`, `created_at`. Nullable columns are added (zero-downtime "Expand" step, see `volontariapp-db-migration` playbook):

| Column | Type | Role |
| :--- | :--- | :--- |
| `role` | `varchar(20)`: `PARTICIPANT` or `ORGANIZER` | Distinguishes creator reward. Nullable for legacy rows. |
| `rank` | `int` nullable | Registration rank among confirmed attendees. Null for organizer. |
| `formula_version` | `int` nullable | Formula version applied. Null for legacy rows. |
| `event_pool` | `int` nullable | Event prize pool `P`, for auditing totals. |

All four columns are nullable, matching the migration in `ms-user` PR #76.

The composite key `(event_id, user_id)` remains valid: a user receives at most one credit per event (organizer or participant, never both, see [03](03-formule.md)).

Planned index for periodic leaderboards ([09](09-leaderboard.md)): `(created_at, user_id)`. Not included in PR #76; scheduled for milestone S7.

## 4. Event (ms-event)

- `awardedImpactScore`: **no longer input by creator**. It cannot become a "computed output in `ms-event`" because attendance lives in `ms-social` and computation occurs in `post-processor-user` (see [06](06-flux-asynchrone.md)). It remains in the database for historical auditing and backward compatibility with legacy events.
- A nullable `scoring_version` column on `events` flags events created under the new formula. Null value indicates legacy event, invoking fallback behavior (see [06](06-flux-asynchrone.md), section 5).
- Duration is not persisted as a dedicated column; it is derived from `startAt` and `endAt`.
