# 01 - Current State

Facts identified in the codebase as of 2026-10-30. The "Source" column distinguishes elements that were **reviewed** on this date from those **identified through exploration** which must be re-verified prior to implementation.

## 1. Existing Functionality

| Element | Location | Source |
| :--- | :--- | :--- |
| User cumulative score `total_impact_score` | `npm-packages/packages/domain-user/src/models/user.model.ts:38` | explored |
| Event points `awardedImpactScore` (creator-provided, default 0 backend-side) | `npm-packages/packages/domain-event/src/models/event.model.ts:77` | explored |
| Idempotent ledger `impact_score_credits`, composite key `(event_id, user_id)`, columns `score`, `created_at` | `ms-user/src/migrations/domain/1792100000000-CreateImpactScoreCredits.ts` | explored |
| Credit upon `FINISHED`: `orIgnore` insertion in ledger, total `increment`, outbox entry `user.impact_score_credited`, one transaction per participant | `post-processors-runner/post-processor-user/src/core/services/impact-score-crediter.service.ts:42-123` | reviewed |
| Emitting `event.finished` with `{eventId, eventType, awardedImpactScore}` in status change transaction | `npm-packages/packages/domain-event/src/repositories/postgres-event.repository.ts:289-324` (payload `300-304`) | reviewed |
| Registration: `PARTICIPATE` edge created via `MERGE` without any properties | `npm-packages/packages/domain-social/src/repositories/neo4j-participation.repository.ts:89-98` | reviewed |
| Participant listing: no `ORDER BY`, pagination via `SKIP/LIMIT` | `neo4j-participation.repository.ts:197-211` | reviewed |
| Real-time notification `user.impact_score_credited` followed by toast "+N impact points" | `nativapp/src/hooks/useNotificationHandlers.ts:172-179` | explored |
| Impact rank tier scale computed client-side, calibrated at 100 points per event | `nativapp/src/shared/lib/impact-ranks.ts` | explored |
| Event form: point presets 25, 50, 100, 200, 500 (custom range 0 to 10,000), default 100; duration presets 1, 2, 3, 4, 8, 24 h (custom range 0.5 to 720 h); capacity presets 5, 10, 20, 50, 100 (custom range 1 to 5,000) | `nativapp/src/components/forms/EventInfoGrid.tsx`, `EventDurationModal.tsx` | explored |
| Badges: 13 badges already evaluated upon `event.finished` | [badges](../badges/README.md) | docs |

## 2. Gaps and Missing Pieces

| Missing Feature | Consequence |
| :--- | :--- |
| No registration ordering (`PARTICIPATE` edge lacks timestamp, unordered query) | Impossible to identify "earliest registrant". |
| No concept of attendance (searches for `check-in` and `attendance` returned no results; scope: `domain-social`, `ms-social`, `ms-event`) | Creation form promises attendance validation that backend does not execute: all `PARTICIPATE` relations receive points. |
| Organizer receives no credit (no `PARTICIPATE` edge) | No incentive for event organizers. |
| No explicit duration field | Duration must be derived from `endAt - startAt`. |
| No impact rank stored on backend | Thresholds live exclusively in `nativapp`. |
| No top-N query by points | No user leaderboard ranking. |

## 3. Unverified Assumptions

- **Is capacity enforced?** Exploration did not locate where registration is blocked when an event is full. Computing `currentParticipants` and filtering live in the gateway (`api-gateway/src/modules/event/services/event-participants.service.ts:40`, `ranking/helpers/ranked-event-filter.helper.ts:24`), and `0` appears to signify unlimited. Must verify in `ms-social` before relying on `N <= beta`.
- **Who triggers `FINISHED` status?** Manual action by organizer or scheduled job: open in [badges/07](../badges/07-evenement-event-finished.md).
- **Can an organizer also have a `PARTICIPATE` edge?** Unverified. The rule in [03](03-formule.md) excludes the organizer from participant calculations as a safeguard.

## 4. Naming Traps

"Score" and "rank" already denote separate concepts in the platform:

- `matching/05`: Recommendation score in `ms-ranking` (structural and semantic, versioned `FORMULA_VERSION`).
- Client-side impact ranks (`impact-ranks.ts`).

This documentation dossier refers strictly to **points** and **registration rank**, and creates nothing inside `ms-ranking`, whose architectural mandate is to own no state content ([matching](../matching/README.md)). `ms-ranking` already consumes `event.finished` for its own trigger flows: it operates as an independent consumer separate from point calculation.
