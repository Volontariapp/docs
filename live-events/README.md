# Join a Live Event (`live-events`)

This folder describes a `nativapp` feature: from the app's central button, offer the user to **join an event that is happening right now near them**, with the walking route and walking time, then (later tier) share their position with the organizer so they do not get lost on the way. The numbered design documents are in French.

> [!NOTE]
> **Status as of 2026-11-07, re-checked on 2026-12-02: tiers P1 to P4 are merged on `main`.** The P4 front end (participant position sharing, organizer live map) has since been merged in `nativapp` (#117, #118). See [Delivered by tier](#delivered-by-tier) and [Delivered vs designed](#delivered-vs-designed). The decisions are in [02](02-decisions.md). The design findings come from reading the code on 2026-11-07; each finding carries its path (and its line when it was read). What remains unverified is listed in [06](06-risques-et-verifications.md). When in doubt about what exists, the code and the `volontariapp-*` skills are authoritative.

> [!WARNING]
> **Two facts change the nature of the work.**
> 1. **Nothing starts an event automatically.** `IN_PROGRESS` is only set by the organizer (or an admin) through `changeState`; the only job that changes a state is the `withFallback` fallback that replays that same `changeState` when `ms-event` is unavailable (`workers-runners/worker-event/src/workers/handlers/fallback/fallback-change-event-state.handler.ts:36-37`). The "live" rule must therefore rely on dates, not on the state alone ([01](01-etat-des-lieux.md) section 4).
> 2. **The demo data contained no ongoing event**: the seed created events in the past or at least one day ahead ([01](01-etat-des-lieux.md) section 7). Batch LE-04 adds some.

## Delivered by tier

| Tier | State | Merged PRs |
| :--- | :--- | :--- |
| P1 | Delivered | `nativapp` #111 (foundation), #112 (screen), #114 (central button and navigation), #115 (test fix); `api-gateway` #109 (seed of ongoing events, options `liveEventCount` and `liveEventDurationMinutes`) |
| P2 | Delivered | `nativapp` #112 (screen, walking route) |
| P3 | Delivered | `proto-registry` #41 (`end_at_from`); `npm-packages` #302 (automatic regeneration) and #301 (`contracts` 4.10.0, `domain-event` 3.16.0, `messaging` 2.33.0); `ms-event` #91; `api-gateway` #110; `nativapp` #116 |
| P4 | Delivered | `ws-service` #54 (`src/modules/live`); `api-gateway` #111 (`PUT` and `DELETE /live/events/:eventId/sharing`); `nativapp` #117 (participant sharing, LE-11a) and #118 (organizer live map, LE-11b) |

Follow-ups in the original plan: trials V3 (proxy, inbound messages) and V4 (device), see [06](06-risques-et-verifications.md). The `docs` PR #10 included the design review. Details per batch are in [05](05-plan-de-pr-et-lots.md).

## Delivered vs designed

| Topic | Designed | Delivered |
| :--- | :--- | :--- |
| `ws-service` module | Flat files | `src/modules/live` with a SOLID structure: transport controller and gateway, use case services, injected repository interfaces (authorization, position, rate), Redis implementations |
| `DELETE` of sharing without authorization | Not specified | 204 response without notification |
| Position rate | Rate limiting | Redis key `live:rate` set with `SET NX PX` |
| Identifiers | Not constrained | Pattern `^[A-Za-z0-9_-]{1,128}$` |
| Allowed states (gateway) | Live event | Allow list: `PUBLISHED` and `IN_PROGRESS`; `DRAFT` refused |
| Refusal at the gateway | Distinct errors | `EVENT_NOT_FOUND` 404 for every refusal (no existence leak) |
| Gateway HTTP client to `ws-service` | Not specified | axios client without redirects |
| Seed | Normal, ending soon and full profiles | Full profile: capacity 1 |
| GPS | Not specified | "My event" section on the first page of participations |

## Where to start

1. [02 - Decisions](02-decisions.md): what is decided, and what remains open with a default value.
2. [05 - PR plan and batches](05-plan-de-pr-et-lots.md): the order of PRs, what runs in parallel, which agent takes which batch.
3. [03](03-nativapp.md) and [04](04-contrats-et-backend.md): the technical details of a batch.

## The principle in five lines

1. The central button (`QuickActionsModal`) gets a third action. It opens a shared root screen `LiveEvent`: "My live event" (if the user takes part in an ongoing event) and "Around me" (suggestions).
2. The client searches with the existing `GET /events` route (2 km area, states `PUBLISHED` and `IN_PROGRESS`, date window) then **filters on the client**: the event is ongoing, and there is enough time left to get there and stay.
3. The walking time comes from OSRM (pedestrian host `routing.openstreetmap.de/routed-foot`), called directly from the app. The route is drawn in the app with `react-native-maps`.
4. Joining uses the existing `POST /social/events/:eventId/participate` route. A full event is shown greyed out and cannot be joined.
5. Position sharing (tier 4) is **separate, optional and off by default**, visible to the organizer only, rounded to about 100 m, and never stored in a database.

## Tiers

| Tier | Content | Repositories touched | Contract change |
| :--- | :--- | :--- | :--- |
| P1 | Button, search, list of 3 plus full events greyed out, participation | `nativapp`, `api-gateway` (demo seed) | None |
| P2 | Walking route, walking time, shared "Live event" screen | `nativapp` | None |
| P3 | Server-side `endAtFrom` filter (removes the search truncation) | `proto-registry`, `npm-packages`, `ms-event`, `api-gateway`, `nativapp` | One proto field |
| P4 | Position sharing with the organizer (reduced version) | `npm-packages` (`messaging`), `ws-service`, `api-gateway`, `nativapp` | WebSocket types, no proto |
| P5 | Out of scope: end reminder, starting a live event, server-side capacity, "friends" audience | to be decided | to be decided |

**The P1 + P2 demo requires no contract or service change**: it is usable after batches LE-02, LE-03a, LE-03b and LE-04.

## Navigation

| File | Content |
| :--- | :--- |
| [01 - Current state](01-etat-des-lieux.md) | What exists, with evidence (paths, lines, measurements) |
| [02 - Decisions](02-decisions.md) | Decisions validated on 2026-11-07, open decisions with a default value |
| [03 - nativapp](03-nativapp.md) | Files, types, constants, request, selection rule, screens, tests |
| [04 - Contracts and back end](04-contrats-et-backend.md) | Proto field, npm contracts, gateway, ws-service, Redis, network, privacy |
| [05 - PR plan and batches](05-plan-de-pr-et-lots.md) | PR order, parallel waves, batches LE-01 to LE-13, instructions for sub-agents |
| [06 - Risks and checks](06-risques-et-verifications.md) | What is not verified, risks, test plan |

## Architecture decisions (summary ADRs)

| # | Decision | Rejected alternative | Main reason |
| :--- | :--- | :--- | :--- |
| ADR-1 | Filter "live" on dates on the client (existing `isEventLive`, plus `end > now`, state other than `CANCELLED` and `FINISHED`) | Filter on `IN_PROGRESS` alone | No automatic transition starts an event ([01](01-etat-des-lieux.md) section 4) |
| ADR-2 | Route from pedestrian OSRM called from the app | OpenRouteService, deep link to Apple Maps or Google Maps | No key or secret, route drawn in the app, front end not deployed (demo). `router.project-osrm.org` ignores the pedestrian profile |
| ADR-3 | A single contract cycle: 1 `proto-registry` PR, 2 `npm-packages` PRs (one automatic, one manual) | One cycle per feature | Each cycle requires the STOP, the publication and the unlock |
| ADR-4 | Sharing authorization written to Redis by `ws-service`, on an internal call from the gateway | The gateway writes to Redis directly (initial option B) | The gateway `NetworkPolicy` does not allow Redis in production ([04](04-contrats-et-backend.md) section 9) |
| ADR-5 | Sharing audience: the organizer only, through the existing user room | Per-event rooms from V1 | Only one person receives: `notifyUser` is enough. Per-event rooms are useful when the audience grows (P5) |
| ADR-6 | No position sharing between strangers | Public map of participants | Risk of tracking a person; personal data (`AGENTS.md` section 6) |
| ADR-7 | Arrival detected by the client on its raw position (never sent), server fallback at 150 m | Arrival at 50 m computed by `ws-service` | The server only receives a rounded position (a cell of about 110 m by 73 m in Paris): a 50 m threshold might never trigger |
| ADR-8 | Internal `ws-service` endpoint protected by the internal token **bound** to the user concerned (`token.id === userId`), on a path outside `/socket.io` | Any valid internal token | `signInternal` signs a user identity, and these tokens travel in all gRPC metadata ([04](04-contrats-et-backend.md) section 7) |
