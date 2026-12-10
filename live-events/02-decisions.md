# 02 - Architectural & Product Decisions

> Condensed translation. The full original is in French: [02-decisions.fr.md](02-decisions.fr.md).

## 1. Decisions Ratified by Lead Dev (2026-11-07)

| # | Decision | Source |
| :--- | :--- | :--- |
| D1 | "Live Event" = `isEventLive` (`IN_PROGRESS` status, or `now` between `startAt` and `endAt`), **and** `endAt > now`, **and** status neither `CANCELLED` nor `FINISHED`. Applies equally to area search and "My Live Event" | Meeting; codebase audit 2026-11-07 |
| D2 | Search Bounding Radius: **2 km walking distance**. No farther: "otherwise volunteers never arrive in time" | Meeting |
| D3 | Exclude events concluding too soon: if remaining duration is less than walking time plus minimum attendance time, event is discarded. Minimum presence time (15 min) proposed as baseline | Meeting |
| D4 | Propose at most **3 joinable events**, sorted by walking duration ascending. **Full events** are presented in a separate, **greyed-out** non-joinable section ("Other Events (Full)") | Meeting |
| D5 | Mobile Entrypoint: **third action in `QuickActionsModal`** (central green FAB). Label adapts dynamically if the user is already participating in an ongoing event ("My Live Event"). Unified screen encapsulates both views | Meeting |
| D6 | Routing Engine: **Public OSRM**, called from the mobile client, path rendered in-app. Uses pedestrian endpoint `routing.openstreetmap.de/routed-foot` (`router.project-osrm.org` only routes motor vehicles) | Meeting and benchmark ([01](01-etat-des-lieux.md) Section 8) |
| D7 | Location Sharing: **Reduced footprint approved**. Opt-in by default, per-event consent, rounded to ~100m grid precision, foreground execution only, automated teardown (arrival, finish, app backgrounding), zero disk persistence, omitted from logs | Meeting |
| D8 | No public peer-to-peer participant map (stalking and privacy concerns) | Meeting |
| D9 | Option B for sharing authorization (gateway checks participation, `ws-service` reads authorization state in Redis), adapted per D13 | Meeting |
| D10 | Complete technical documentation first, followed by parallelized work batches delegated to subagents | Meeting |
| D11 | Minimal contract lifecycle: `proto-registry` first, followed by **at most 2 PRs in `npm-packages`** | Meeting |
| D12 | Event-scoped WebSocket rooms deferred to future milestones | Meeting |

## 2. Technical Decisions Derived from Code Verification

| # | Decision | Rationale & Evidence |
| :--- | :--- | :--- |
| D13 | **Adapted Option B**: Gateway does not communicate with Redis directly; it validates participation then calls an internal endpoint on `ws-service`, which writes authorization to Redis | Gateway `NetworkPolicy` prohibits direct Redis connections in production ([01](01-etat-des-lieux.md) Section 6). Gateway has authorized egress to `ws-service` |
| D14 | **Audience V1: Organizer only**, via existing user room. No event rooms in V1 | Single recipient: `notifyUser(organizerId, ...)` suffices. Event rooms reserved for multi-user audience expansions |
| D15 | Location sharing WebSocket message contracts defined in `@volontariapp/messaging` (new `live` domain), including authorization payload | Single shared source of truth across gateway, `ws-service`, and `nativapp` |

## 2 bis. Decisions Ratified Post-Review (2026-11-07)

| # | Decision | Rationale & Evidence |
| :--- | :--- | :--- |
| D16 | **Retain Milestone P3** (Q2 = A): add `end_at_from` proto field with formal contract update | Ratified by Lead Dev |
| D17 | **Client-side Arrival Detection**: client detects destination reached via raw GPS (never shared); invokes `DELETE` with reason `ARRIVED`. Server-side safety fallback: `ws-service` terminates sharing if rounded coordinate falls within 150m of event | Server receives coordinates rounded to ~100m grid cells; a tight 50m threshold risks failing to trigger |
| D18 | **Internal `ws-service` Endpoint**: verified Internal Token bound to targeted user (`token.id === userId` in body or path), mounted under `/internal/live`, never under `/socket.io`; `ws-service` re-verifies 8h ceiling on `expiresAt` | Internal token encapsulates caller identity and propagates across gRPC metadata ([01](01-etat-des-lieux.md) Section 5) |
| D19 | **Capacity Evaluation**: `maxParticipants <= 0` treated as unlimited (matches gateway ranking); full evaluated as `maxParticipants > 0` and `currentParticipants >= maxParticipants` | Legacy data contains 0 values ([01](01-etat-des-lieux.md) Section 3) |
| D20 | **"My Live Event" includes events organized by user** (central FAB label and screen section) | Ratified by Lead Dev |
| D21 | **STOP Rule Process Isolation**: Batches modifying `proto-registry` or `npm-packages` (LE-01, LE-05) execute in isolated agent subshells | Prevents cross-session marker locking ([05](05-plan-de-pr-et-lots.md) Section 1) |

## 3. Open Architectural Decisions (Applied Defaults)

| # | Question | Options | Applied Default | Impact of Change |
| :--- | :--- | :--- | :--- | :--- |
| Q1 | Sharing Audience | **A.** Organizer only. **B.** Organizer + mutual friends. **C.** All attendees (discarded) | **A** | B adds `ms-social` RPC and room-per-event logic |
| Q2 | Add `endAtFrom` to Proto IDL | **A.** Yes (1 proto PR, 1 automated npm PR). **B.** No: rely on client-side filter with `limit=100` and 24h window | **A (Ratified D16)** | B would remove LE-01, LE-06, LE-07, LE-10 |
| Q3 | Server-side capacity enforcement on RSVP | **A.** No, client displays disabled state (V1). **B.** Yes, gateway checks before `participate` (HTTP 409) | **A** | B adds optional batch LE-12 |
| Q4 | Maximum Walking Duration | 20 min, **30 min**, 40 min | **30 min** | Tunable constant |
| Q5 | Minimum Useful Attendance Time | 10 min, **15 min**, 30 min | **15 min** | Tunable constant |
| Q6 | Maximum Full Events Rendered | 1, **2**, 3 | **2** | Tunable constant |
| Q7 | Location Transmission Interval | 15s, **30s**, 60s (never 10 min) | **30s** | Tunable constant |
| Q8 | "Event Finishing Soon" Push Reminder | **A.** Out of scope. **B.** Delayed BullMQ job | **A** | B adds worker queue handlers |
| Q9 | Start Live Event from Mobile | **A.** Deferred. **B.** Reuse existing manual toggle (`EventDetailsTab.tsx:217`) | **A** | B is a small `nativapp` addition |
