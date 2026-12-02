# Scoring - Event Points

This folder describes the points system that rewards creating and taking part in events: the problem, the formula, the data model, the asynchronous flow and the impacts per repository. The numbered design documents are in French.

> [!NOTE]
> **Status as of 2026-10-30: design validated and implemented in open PRs. Re-checked on 2026-12-02: the implementation is on `main`.**
> - What existed before: a fixed impact score per event, entered by the creator, credited at `FINISHED` to every registered participant ([01](01-etat-des-lieux.md)).
> - What is decided and implemented: points computed by formula (cap of +100 % of the average), attendance validated by the creator, decreasing bonus by registration order, a bonus for the creator from 3 attendees.
> - Where, on `main` (re-checked on 2026-12-02): the pure calculator `computeEventScoring` in `@volontariapp/shared` (`packages/shared/src/scoring/`), the credit in `post-processor-user` (`ImpactScoreCrediter`, `event-finished-impact-score.post-processor.ts`), the attendance route `POST /social/events/:eventId/attendance` and the leaderboard route `GET /users/leaderboard` in `api-gateway`. The original PR list is in [07](07-contrats-et-impacts-par-repo.md).
> - What remains open: see "Open decisions".

## In one sentence

When an event moves to `FINISHED`, a post-processor computes a prize pool from the duration, the number of attendees and the fill rate, splits it among the attendees by registration order (the first to register gets the most, but the gap stays bounded), pays a bonus to the creator, then `ws-service` notifies everyone.

## Decisions made

| # | Decision | Reason |
| :--- | :--- | :--- |
| 1 | Rank `i` is the registration order (`registered_at`), recomputed at closing among the attendees. An unregistration moves the following ones up. | No visible rank before the end, so no dispute and no gap to handle. |
| 2 | Only validated attendees count, for `N` as well as for the rank. | Without attendance, the first-registrant bonus could be farmed by registering without coming. |
| 3 | The creator validates attendance by ticking the participants in the app. | A single trusted actor, no QR code or geolocation to secure. |
| 4 | The creator no longer enters points. The score is no longer a form input. | Prevents a creator from setting 10,000 points to attract people. Implementation detail in [06](06-flux-asynchrone.md). |
| 5 | `alpha` (duration) is a versioned table of tiers. | The free durations of the form (0.5 h to 720 h) always fall into a tier. |
| 6 | A capacity `>= 1` is required to earn points. Old events with `maxParticipants = 0`: fill bonus at 0. | Avoids division by zero and a guaranteed maximum bonus in unlimited mode. |
| 7 | No backfill. `impact_score_credits` is not rewritten. Only the front-end rank thresholds are recalibrated. | The data is missing for the history (order, attendance, duration). |
| 8 | The leaderboard is included in the docs as a design. | At design time, the backend had no top-N query by points. A `GET /users/leaderboard` route now exists (re-checked on 2026-12-02). |
| 9 | The exponent stays `0.3`. Each share is capped at `+100 %` of the average (`2 x P / N`) for every rank, the excess is redistributed to uncapped ranks until stable, then rounded with the largest remainder method. Monotonic result, ties possible at the cap. | Without a cap, the first gets +248 % of the average at `N = 200`, against the anti-dispersion goal. See [04](04-exemples-et-simulations.md), section 3. |
| 10 | The creator bonus is only paid from 3 attendees (`MIN_ATTENDEES_FOR_ORGANIZER_POINTS = 3` in `@volontariapp/shared`). `N = 0`, 1 or 2: bonus at 0. | Basic anti-Sybil: a creator does not get rich with one or two accomplice accounts. |
| 11 | Largest remainder rounding: the sum of the `P_i` equals `P`. | Auditable distribution, no more 4-point drift at `N = 200`. |
| 12 | Cancelled event: no points, because `event.finished` is the only trigger of the computation. | Consistent with the flow in [06](06-flux-asynchrone.md). The check-in locking rule remains open. |
| 13 | `formula_version` is `1`. | Nothing is deployed with an earlier version. |
| 14 | The pure calculator lives in `@volontariapp/shared` (`computeEventScoring`). | Shared between the backend and the front-end estimate. |

## Open decisions

| Topic | Proposal | Impact |
| :--- | :--- | :--- |
| `alpha` bounds | `<= 2 h`: 1.0; `<= 4 h`: 1.5; `<= 24 h`: 2.5; beyond: 4.0. To validate (8 h and 24 h give the same tier, and 30 days the same as a weekend). | Fairness between durations, abuse through very long events. |
| Who triggers `FINISHED` | Question already open in [badges/07](../badges/07-evenement-event-finished.md). | Credit delay. |
| Cancelled event: exact rule | No points is decided (decision 12). What happens to a check-in already ticked before a cancellation remains to be set. | Check-in consistency. |
| Anti-Sybil beyond the threshold | The 3-attendee threshold is decided (decision 10). Remaining: a cap on points per user and per period, a cap on rewarded events per creator and per day. | See the risks in [10](10-plan-de-livraison-et-risques.md). |
| Where to lock at `FINISHED` | `ms-social` has no event state and does not enforce it. To be put in `ms-event` or carried by an event state in `ms-social`. | Integrity of `N` and of the ranks, see [05](05-modele-de-donnees-et-checkin.md). |

## Glossary

| Term | Meaning |
| :--- | :--- |
| Impact score (`total_impact_score`) | A user's cumulative total of points, in `ms-user`. "Points" in these docs. |
| Event points | Share of the prize pool credited to a participant for an event. |
| Prize pool (`P`) | Total points distributed to the participants of an event. |
| Creator bonus | Points paid to the organizer, computed separately from the prize pool. |
| Registration rank | Position `i` of an attendee in the registration order. Unrelated to the impact rank. |
| Impact rank | Level tier shown by `nativapp` (ROOKIE HELPER to ATLAS TITAN), derived from the impact score. |
| Ranking | Reserved for `ms-ranking` (recommendation of events and posts, [matching](../matching/README.md)). Never used here for points. |

## Navigation

| # | Document | Content |
| :--- | :--- | :--- |
| 01 | [Current state](01-etat-des-lieux.md) | Verified facts, what is missing, unverified points. |
| 02 | [Problem and principles](02-probleme-et-principes.md) | Why, goals, anti-dispersion. |
| 03 | [Formula](03-formule.md) | Parameters, tiers, creator and participants, edge cases. |
| 04 | [Examples and simulations](04-exemples-et-simulations.md) | Script-generated tables, gap with the mockups. |
| 05 | [Data model and check-in](05-modele-de-donnees-et-checkin.md) | Columns, edges, ledger. |
| 06 | [Asynchronous flow](06-flux-asynchrone.md) | From `FINISHED` to the notification. |
| 07 | [Contracts and impacts per repository](07-contrats-et-impacts-par-repo.md) | proto, packages, services, STOP rule. |
| 08 | [nativapp impacts](08-impacts-nativapp.md) | Form, check-in, ranks. |
| 09 | [Leaderboard](09-leaderboard.md) | Design of the user ranking. |
| 10 | [Delivery plan and risks](10-plan-de-livraison-et-risques.md) | Slices and risks. |

## Flow overview

```mermaid
flowchart LR
  C[Creator ticks the attendees] --> S[(ms-social<br/>checked_in_at)]
  C --> F[Creator moves the event to FINISHED]
  F --> E[ms-event<br/>UPDATE + outbox event.finished]
  E --> R[[Redis stream event:finished]]
  R --> P[post-processor-user<br/>computation + idempotent credit]
  S -. ordered attendees .-> P
  P --> U[(ms-user<br/>impact_score_credits + total)]
  P --> O[outbox user.impact_score_credited]
  O --> W[ws-service]
  W --> N[nativapp: toast + profile]
```
