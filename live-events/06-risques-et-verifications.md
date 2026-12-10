# 06 - Risks and Verifications

## 1. Verifications

Review from 2026-11-07: eight items resolved via code inspection, two remain to be tested (V3, V4 partially). Post-delivery update (2026-11-07): V4 completed via curl, device test pending; V3 to be tested after deployment.

| # | Item | Result | Consequence |
| :--- | :--- | :--- | :--- |
| V1 | What happens to an event if **geocoding fails**? | **Resolved via code inspection.** `location` is nullable (`domain-event/src/models/event.model.ts:38-44`); geocoding is asynchronous in `worker-event` (`app.module.ts:92-95`); failure marks the saga as `FAILED`. **Inference**: invisible via `ST_DWithin`, including immediately after creation | Seed script awaits geocoding; an event without coordinates is excluded from live view (accepted) |
| V2 | Does the **creation form** accept a start time equal to now or in the past? | **Resolved.** Yes, starting from today 00:00 (`nativapp/src/api/event/event.schema.ts:26-35`); backend only enforces start before end (`event.service.ts:81`) | Seed script is not the only demonstration source |
| V3 | Do **inbound** messages traverse the gateway proxy? | **To be performed post-deployment** (test required). Based on code inspection, proxy performs upgrade then tunnels (`ws-proxy.middleware.ts:93-144`); `ws-service` #54 and `api-gateway` #111 are merged but not deployed | To be tested before LE-11a: `socket.io-client` through gateway, emit message, observe on `ws-service` side. If failing, modify proxy |
| V4 | OSRM pedestrian routing: `table`, `geometries=geojson`, `User-Agent` | **Curl tested, device test pending.** `table` and `route` in GeoJSON work (curl, [01](01-etat-des-lieux.md) section 8). Sending `User-Agent` via React Native **untested** on real device (screen delivered via nativapp #112) | To test on device. Without `User-Agent`: risk of host rate-limiting or blocking |
| V5 | Does `@volontariapp/logger` mask `latitude` and `longitude`? | **Resolved: no** (`logger/src/masking.ts:4-22`) | Add `masking.keys` in `ws-service/src/main.ts` (LE-08a); never log interpolated coordinates |
| V6 | HTTP controller in `ws-service`, egress to Redis | **Resolved.** No controller currently present, Express server available (`main.ts`); Redis egress allowed (`ws-service.yaml:66-81`) | Add a controller (LE-08a); no `deploy` batch needed |
| V7 | Serialization of `statuses` and `area` in `GET /events` | **Resolved by precedent**: Explore already sends these parameters via axios `params` (`explore-search.utils.ts:26-37`), gateway converts statuses (`search-events.request.dto.ts:50-56`) | Same path; not tested end-to-end with the new parameters |
| V8 | Does the gateway preserve `ms-event` sorting order? | **Resolved: yes** (`search-events.response.dto.ts:16`, enrichment in place) | Client still resorts by walking duration |
| V9 | Does `ValidationPipe` reject unknown parameters? | **Resolved: no** (`{ transform: true }` without `whitelist`, `api-gateway/src/main.ts:71`): parameter is ignored | LE-10 can be merged before deploying LE-07 |
| V10 | Location permission copy text | **Resolved**: `nativapp/app.json:37-40` (not `app.config.js`), only mentions nearby events; `locationAlwaysAndWhenInUsePermission` declared without active usage | Rewrite in LE-11a; verify if `app.config.js` overrides these keys |
| V11 | Remaining unverified items | Direct SQL `UPDATE` outside migrations; index on `end_at`; `system-seed.service.ts`; `react-native-maps` mock in `jest.setup.js`; available error codes in `errors-nest`; gateway HTTP client | Each to be verified at the start of the relevant batch |

OSRM test commands (V4):

```bash
curl -s -A "volontariapp-demo/0.1" "https://routing.openstreetmap.de/routed-foot/table/v1/foot/2.3522,48.8566;2.3376,48.8606;2.3200,48.8700?sources=0&annotations=duration"
```

```bash
curl -s -A "volontariapp-demo/0.1" "https://routing.openstreetmap.de/routed-foot/route/v1/foot/2.3522,48.8566;2.3376,48.8606?overview=full&geometries=geojson"
```

## 2. Risks

| # | Risk | Severity | Planned Mitigation |
| :--- | :--- | :--- | :--- |
| R1 | No event currently active in demo data: screen appears broken | High | LE-04 (seed); V2 |
| R2 | Full event not detected: participant count failure is silent (value from `ms-event`, likely 0) | Medium | Accepted for demo; server does not block participation either; LE-12 optional. Capacity 0: unlimited (D19) |
| R3 | Public OSRM instance unavailable or rate-limited (1 request per second, no SLA) | Medium | Request queue, 60s cache, crow-flies fallback marked as "estimated" |
| R4 | Third-party tracking of an individual (location sharing) | **High** | ADR-6: organizer only, disabled by default, 100m rounding, TTL, termination upon arrival, no history stored |
| R5 | Coordinate leakage in application logs | High | Team rule, V5, unit test or code review in LE-08 and LE-09 |
| R6 | `nativapp` sends `endAtFrom` before backend deployment | None | Gateway ignores the parameter (V9); client-side filter remains active |
| R7 | Two concurrent bumps of `@volontariapp/contracts` (automatic PR A and manual PR B) | Medium | Merge A first, rebase B onto A; run `changeset version` only after rebase |
| R8 | STOP rule locks all subagents of a session that edited `proto-registry` or `npm-packages` (verified: they share its `session_id`) | High if ignored | Execute LE-01 and LE-05 in separate `claude -p` processes (D21); `release` lifts the lock across sessions |
| R13 | Internal endpoint of `ws-service` called with arbitrary internal token (21 allowed sources on network) | High | Token scoped to `userId`, route outside `/socket.io`, rate-limit cap rechecked (D18) |
| R14 | Arrival never detected due to location rounding | Medium | Client-side arrival detected on raw position, server fallback at 150m (D17) |
| R15 | Location sharing survives access token expiration, account block, or account deletion | Low | Bounded by grant TTL; known limitation |
| R16 | Ghost marker displayed for organizer (participant app killed) | Low | Client-side cleanup after 120s ([03](03-nativapp.md) section 8) |
| R17 | Stale demo: seeded events conclude 3 hours after seeding | Medium | Rerun seed script prior to each demo; configurable duration |
| R18 | Multiple copies of `@volontariapp/database` after bumping `domain-*`: TypeORM fails (`No metadata for EventQueueModel`, `No mapping registered from JobsOutboxEntity`) and all writes return 500 (encountered on `ms-event` #91) | High | Verify `yarn.lock` (single copy of `database`); align `database`, `shared`, and `outbox` with domain versions; inspect CI `e2e-diagnostics` artifact (service logs) |
| R9 | `isEventLive` counts an `IN_PROGRESS` event whose end time has passed (organizer forgets to finish) | Low | `endAt > now` guard in selection rule |
| R10 | Event started by organizer **before** its scheduled start time is excluded by `startDateTo = now` | Low | Known limitation, accepted |
| R11 | Event without end date appears to finish now (`formatTimestamp`) | Low | Excluded from live view: acceptable for demo |
| R12 | Position refreshed only every 30s: organizer marker may appear delayed | Low | Display timestamp; arrival termination avoids phantom markers |

## 3. Test Plan

| Level | Scope | Location |
| :--- | :--- | :--- |
| Unit | Selection rule, routing service, hooks, `live.position` handler, authorization checks, `endAtFrom` filter | Each repository, per `AGENTS.md` section 3 (isolated mocks and factories) |
| Contract | `buf lint`, `buf breaking`; package build prior to any changeset | `proto-registry`, `npm-packages` |
| Integration | Gateway call to `ws-service` with scoped internal token; rejection of token belonging to different user; request through proxy to `/socket.io/../internal/live/grants` does not reach controller; inbound message through proxy (V3) | CI |
| E2E | Full user journey via CI | **Never run locally**: push and inspect the `e2e` workflow run |
| Manual | Refer to demonstration scenario | Simulator with mocked location coordinates |

## 4. Demonstration Scenario

1. Run seed script LE-04 right before the demo (normal profile, near-end profile, full profile: [04](04-contrats-et-backend.md) section 6.1) and wait for geocoding; alternatively, create events directly from the app (V2).
2. Simulate phone position nearby (custom coordinates in device simulator).
3. Tap the center button, "Join a live event": three cards displayed sorted by walking time, full event grayed out, event ending too soon excluded.
4. Join the first event: it transitions to "My live event" showing route line and remaining time.
5. Tap the center button again: label has changed to "My live event".
6. Disconnect network connectivity to OSRM: list displays with "estimated" badge.
7. Milestone 4: enable live location sharing, verify rounded marker on organizer device, followed by arrival termination (detected by participant device).
