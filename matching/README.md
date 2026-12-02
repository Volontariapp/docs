# Personalized Ranking of Events and Posts (`ms-ranking`)

This folder describes, end to end, a microservice that computes in the background **how well each event matches each user** and exposes an endpoint that returns the events that best match the profile of the signed-in user. The numbered design documents are in French.

> [!NOTE]
> **Status as of 2026-10-28, re-checked on 2026-12-02: implemented, including the `ws-service` part (RK-16).** The name `ms-ranking` was decided on 2026-10-18 (ADR-1): `ms-affinity` was only a working name, and `ms-rank` was rejected because `nativapp` already uses "rank" for impact levels (`nativapp/src/shared/lib/impact-ranks.ts`). V1 decisions: [13](13-decisions-v1.md). Documents 01 to 12 describe the design and the state of the code **before** the implementation; when in doubt about what exists, the code and the `volontariapp-*` skills are authoritative.

## Progress (checked in the code on 2026-10-28, RK-16 and RK-21 re-checked on 2026-12-02)

| Plan phase ([14](14-plan-d-implementation.md)) | Status | Where to check |
| :--- | :--- | :--- |
| Protobuf contracts (RK-01 to RK-03) | Done | `proto-registry`: `ranking` package (`GetRankingEvents`, `GetRankingFeed`, `RequestRankingRefresh`, `UpdateUserLocation`, `RecordEventFeedback`) |
| Shared packages (RK-04 to RK-09) | Done | `npm-packages`: `domain-ranking`, `RANKING_*` and `USER_DELETED_RANKING` streams in `shared`, job types in `messaging`, `domain-user` (target `user:deleted:ranking`) |
| Dependent services (RK-10, RK-11) | Done | `ms-social` (`AdminGetRecommendedEventIds`), `ms-post` (reads by identifiers and by authors) |
| `ranking` domain (RK-00, RK-12 to RK-15) | Done | `ms-ranking`, `outbox-ranking`, `post-processor-ranking`, `worker-ranking` (structural scoring and Jev adapter behind `RANKING_JEV_ENABLED`) |
| WebSocket notification and purge (RK-16) | Done | `ws-service`: the `user.deleted` gather waits for `USER_RANKING_DELETED` (`config/default.config.json`); a completed ranking computation job reaches the generic job success feedback, which `@volontariapp/messaging` maps to `ranking.ready` and `ws-service` pushes to the user (`src/post-processors/jobs/job-outbox-success.post-processor.ts`) |
| API Gateway (RK-17) | Done | `api-gateway`: `GET /ranking/events`, `GET /ranking/feed`, `POST /ranking/refresh`, `PUT /ranking/location`, `POST /ranking/events/feedback` |
| Deploy and secrets (RK-18a, RK-18b) | Done | `deploy`: `ms-ranking` manifests, sealed secrets |
| Mobile app (RK-19) | Mostly done | `nativapp`: swipe screen, ranked feed, fallback to the classic list |
| Jev (RK-21) | Done | `worker-ranking`: semantic adapter `src/scoring/adapters/jev-ranking-scorer.ts` (HTTP `POST /v1/systemone`), used only when `RANKING_JEV_ENABLED` is on and `TYPESAFE_API_KEY` is set, behind a circuit breaker; otherwise `NoopRankingScorer` (structural score only) |

Rows RK-18c, RK-18d, RK-20, RK-20b, RK-22 and RK-23 were not checked line by line: see the plan [14](14-plan-d-implementation.md).

## Where to start

1. [13](13-decisions-v1.md): what is decided (takes precedence over 01 to 12 in case of conflict).
2. [14](14-plan-d-implementation.md): what to do, and in which order.
3. 02 to 12: technical details of a step (data model, flows, scoring, reads, creation, tests, risks).

## The principle in five lines

1. **Every write is asynchronous.** A platform event (registration, wish, new event, finished event) triggers a computation **job**.
2. The job reads the social graph (`ms-social`) and the event text (`ms-event`), optionally asks **Jev** (TypeSafe AI) for a semantic judgment, then writes an ordered list `(eventId, score)` into the **`ms-ranking` PostgreSQL database**.
3. **Reads are synchronous**: an indexed query on this table (`GET /ranking/events`), then the gateway loads the event content from `ms-event`.
4. **Edge case** (no list computed for the user yet): `ms-ranking` writes an on-demand computation job and answers **206 `FALLBACK_ACTIVATED`** without data. The app shows the classic event search, then switches to recommendations as soon as it receives the WebSocket notification.
5. **`ms-ranking` owns no event or post content**: only derived, recomputable verdicts. The source of truth for content remains `ms-event` (and `ms-post` for the feed).

**Post feed (included in V1, decision of 2026-10-18).** The same service also ranks posts based on what the user likes, comments on and follows (`GET /ranking/feed`). It reuses the mechanism above; see files 10 to 12.

> [!WARNING]
> **Exception to the "derived verdicts only" principle.** The feed requires a **dated like log** (`ranking_like_log`), because the graph has no dates. This is primary behavioral data, not fully recomputable. It is subject to a 90-day retention, deletion with the account (handled in V1 by `user:deleted:ranking`, [03](03-modele-de-donnees.md) section 5) and the absence of encryption (documented exception: [13](13-decisions-v1.md) decision 30).

## Navigation

| File | Content |
| :--- | :--- |
| [01 - Current state](01-etat-des-lieux.md) | What exists, with evidence (paths, tools) |
| [02 - Target architecture](02-architecture-cible.md) | Deployables, dependencies, data ownership, diagrams |
| [03 - Data model](03-modele-de-donnees.md) | PostgreSQL tables, queries, migrations, locks, retention |
| [04 - Asynchronous flow](04-flux-asynchrone.md) | Triggers, job contracts, handlers, fan-out, idempotency |
| [05 - Scoring and Jev](05-scoring-et-jev.md) | Formula, Jev call, port/adapter, privacy |
| [06 - Reads and 206](06-lecture-et-206.md) | RPC, gateway route, 206 semantics, client behavior |
| [07 - Creating the microservice](07-creation-du-microservice.md) | Exhaustive list of repositories and files to create or modify |
| [08 - Tests, observability, security](08-tests-observabilite-securite.md) | Test strategy, metrics, threats |
| [09 - Delivery plan](09-plan-de-livraison.md) | Order (STOP rule), slices, risks, open questions, demo |
| [10 - Post feed: current state](10-feed-etat-des-lieux.md) | Extension: what the platform already knows about posts, likes, comments, follows |
| [11 - Post feed: design](11-feed-conception.md) | Signals, dated log, candidates, score, triggers, reads |
| [12 - Post feed: plan and risks](12-feed-plan-et-risques.md) | Repositories involved, slices, tests, risks, open questions |
| [13 - V1 decisions](13-decisions-v1.md) | **Read first.** Decisions validated on 2026-10-18, geography, swipe, popularity, explanation codes, account deletion |
| [14 - Implementation plan](14-plan-d-implementation.md) | **Source of the tickets**: order, repositories, skills, acceptance criteria (RK-01 to RK-23) |
| [15 - App](15-nativapp.md) | Front-end scope, findings, changes N1 to N9, journeys to check |
| [16 - Jev or embeddings](16-jev-ou-embeddings.md) | Choice of the semantic scorer and measurement criterion |
| [17 - Notion ticket format](17-format-des-tickets-notion.md) | Template taken from the Backlogs database (file storage EPIC), conversion rules for plan 14 |
| [18 - Tickets per PR](18-tickets-par-pr.md) | 17 condensed tickets (one work batch per PR, 3 hours at most), common settings, dependencies |

## Architecture decisions (summary ADRs)

| # | Decision | Rejected alternatives | Main reason |
| :--- | :--- | :--- | :--- |
| ADR-1 | New `ms-ranking` microservice (name decided on 2026-10-18) | Everything in `ms-social` + `worker-social` | `ms-social` owns the graph, not a derived read model nor a third-party API key. Isolation of Internet egress (Jev) and secrets. |
| ADR-2 | Lists stored in **PostgreSQL** | Redis as storage; Neo4j `MATCHES` relationship | Small, recomputable data read through an index. No new infrastructure (every microservice already has its PostgreSQL). No cache to keep in sync, nothing lost on restart. Exception: the feed like log (primary data), see the warning above. |
| ADR-3 | Computation = **job**; triggers and completion = **events** | Computation in the post-processor; synchronous computation | A slow external call would block the stream batch. The job brings BullMQ retries, the `job_audit` trail and the idempotency guard. |
| ADR-4 | Jev: **one request, N `noul` questions** per user | One request per candidate; `choice` or `score` types | The profile is sent only once. `noul` directly gives a usable probability. |
| ADR-5 | Cold read = **206 + on-demand job + WebSocket** | Synchronous fallback returning a degraded list; 200 `{ status: 'PENDING' }` | Reuses `FALLBACK_ACTIVATED` and the `ws:jobs-outbox-success` circuit. **Review caveat**: 206 is defined as "non-client failure + fallback job", not as "cold state", and the notification required a messaging mapping ([06](06-lecture-et-206.md) section 5, [04](04-flux-asynchrone.md) section 9); that mapping now exists (`ranking.ready`). |
| ADR-6 | **Hybrid** score (structural + semantic) with structural fallback | Jev only; graph only | The graph sees the network, Jev sees the text. A Jev outage does not break the list. |
| ADR-7 | Outbound calls through `Admin*` RPCs with an internal token signed by the service | Reusing user RPCs | Pattern already used by `post-processor-user` (`signInternal`, `ADMIN` role, 4-minute cache). `AdminGetRecommendedEventIds` had to be added. |
| ADR-8 | Opportunistic refresh (stale-while-revalidate) | TTL with deletion | An old list is served (200) and a recomputation is requested in the background. The user never faces an empty list because of its age. |

## Glossary

| Term | Meaning |
| :--- | :--- |
| Structural score | Score from the graph and the history (friends, event type, freshness). Local and deterministic. |
| Semantic score | Probability returned by Jev that the event matches the tastes inferred from the history. |
| Ranking list | A user's `ranking_score` rows, ordered by `rank`. |
| Run | A `ranking_run` row: metadata of a user's last computation. |
| On-demand computation | Job emitted by a read that finds no list (tied to the 206). |
| Fan-out | A platform event that concerns many users generates one computation job per user. |
