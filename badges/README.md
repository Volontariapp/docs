# Badges - Automatic Asynchronous Awarding

This folder describes how the 13 Volontariapp badges are unlocked automatically, and how the user is notified in real time. The numbered design documents are in French.

> [!NOTE]
> **Status: fully implemented (13/13 badges deployed and validated).**
> - Creation and interaction badges: `EVENT_HOST_COUNT_1` ([03](03-evenement-event-creation-successfull.md)), `COMMUNITY_POST_COUNT_1` ([04](04-evenement-post-creation-successfull.md)), `SOCIAL_LIKE_COUNT_10` ([05](05-evenement-post-liked.md)), and `EVENT_WISHLIST_COUNT_10` ([06](06-evenement-event-social-wished.md)).
> - Participation badges: the 9 badges for finished events ([07](07-evenement-event-finished.md)).
> - Points and progress: each badge is worth points (x10 scale) and progress towards each badge can be viewed, see [11](11-points-et-progression.md).

## In one sentence

A microservice emits an event through the outbox. The `pp-user` post-processor consumes it, evaluates the badge rules, writes the badges earned into the `ms-user` database together with a `user.badge_awarded` event (same transaction), and `ws-service` pushes that event to the client, which shows a single modal.

## Decisions made

| # | Decision | Reason |
| :--- | :--- | :--- |
| 1 | Participation counts at `FINISHED` (new `event.finished` event), not at registration. | Repeated register/unregister would be enough to farm the tiers. |
| 2 | A badge is permanent: never removed (unlike, unregistration, content deletion). | Product consistency, and no revocation logic to maintain. |
| 3 | A single WebSocket message per `pp-user` run, with the list of badges earned. | A single modal on the client, no random arrival order. |
| 4 | Participation badges rely on incremental counters in `ms-user`. | `ms-social` knows neither the state nor the type of an event (see [07](07-evenement-event-finished.md)). |
| 5 | No scatter-gather for badges. | A single service decides; there is nothing to aggregate. |

## Catalog of the 13 badges

The visual source of truth is `nativapp/src/components/dataDisplay/badge/badge.config.ts`. The backend seed is `ms-user/src/migrations/domain/1780000000001-SeedDefaultBadges.ts`. The slugs are identical. Names are the French labels shown in the app.

| Status | Slug | Name (in app) | Condition | Triggering event | Document | Points |
| :---: | :--- | :--- | :--- | :--- | :--- | ---: |
| [x] | `EVENT_HOST_COUNT_1` | Bâtisseur·se | Create 1 event | `event.creation_successfull` | [03](03-evenement-event-creation-successfull.md) | 200 |
| [x] | `COMMUNITY_POST_COUNT_1` | Première Plume | Publish 1 post | `post.creation_successfull` | [04](04-evenement-post-creation-successfull.md) | 100 |
| [x] | `SOCIAL_LIKE_COUNT_10` | Soutien du cœur | Like 10 posts | `post.liked` | [05](05-evenement-post-liked.md) | 100 |
| [x] | `EVENT_WISHLIST_COUNT_10` | Curieux·se | Wishlist 10 events | `event_social.wished` | [06](06-evenement-event-social-wished.md) | 100 |
| [x] | `EVENT_PARTICIPATION_TIER_1` | Premier Pas | 1 event | `event.finished` | [07](07-evenement-event-finished.md) | 100 |
| [x] | `EVENT_PARTICIPATION_TIER_2` | Engagé·e | 5 events | `event.finished` | [07](07-evenement-event-finished.md) | 250 |
| [x] | `EVENT_PARTICIPATION_TIER_3` | Pilier | 10 events | `event.finished` | [07](07-evenement-event-finished.md) | 500 |
| [x] | `EVENT_PARTICIPATION_TIER_4` | Figure locale | 20 events | `event.finished` | [07](07-evenement-event-finished.md) | 1000 |
| [x] | `EVENT_SOCIAL_TIER_1` | Cœur Solidaire | 1 social event | `event.finished` | [07](07-evenement-event-finished.md) | 150 |
| [x] | `EVENT_SOCIAL_TIER_2` | Tisseur·se de liens | 5 social events | `event.finished` | [07](07-evenement-event-finished.md) | 400 |
| [x] | `EVENT_ECOLOGY_TIER_1` | Graine d'écolo | 1 ecology event | `event.finished` | [07](07-evenement-event-finished.md) | 150 |
| [x] | `EVENT_ECOLOGY_TIER_2` | Main Verte | 5 ecology events | `event.finished` | [07](07-evenement-event-finished.md) | 400 |
| [x] | `EVENT_HYBRID_ECO_SOCIAL_TIER_1` | Éco-Solidaire | 5 ecology and 5 social | `event.finished` | [07](07-evenement-event-finished.md) | 600 |

## Navigation

| # | Document | Content |
| :--- | :--- | :--- |
| 01 | [Current state](01-etat-des-lieux.md) | What exists, what is missing. |
| 02 | [Target architecture](02-architecture-cible.md) | Common pipeline, `pp-user` rule engine, idempotency, performance. |
| 03 | [`event.creation_successfull`](03-evenement-event-creation-successfull.md) | Badge `EVENT_HOST_COUNT_1`. |
| 04 | [`post.creation_successfull`](04-evenement-post-creation-successfull.md) | Badge `COMMUNITY_POST_COUNT_1`. |
| 05 | [`post.liked`](05-evenement-post-liked.md) | Badge `SOCIAL_LIKE_COUNT_10`. |
| 06 | [`event_social.wished`](06-evenement-event-social-wished.md) | Badge `EVENT_WISHLIST_COUNT_10`. |
| 07 | [`event.finished`](07-evenement-event-finished.md) | The 9 participation badges. |
| 08 | [`user.badge_awarded`](08-evenement-user-badge-awarded.md) | WebSocket push and `nativapp` behavior. |
| 09 | [Contracts and plan](09-contrats-et-plan.md) | Contracts to create, STOP rule, waves, open points. |
| 10 | [`pp-user` technical guide](10-guide-technique-pp-user.md) | Verified facts for the implementation: internal token, gRPC client, pagination, badge writes, outbox, pitfalls. Read before coding. |
| 11 | [Points and progress](11-points-et-progression.md) | Points per badge, deduplicated counters, progress route, rollout and backfill. |
