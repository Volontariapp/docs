# 03 - Mobile Client (`nativapp`)

> Condensed translation. The full original is in French: [03-nativapp.fr.md](03-nativapp.fr.md).

Scope: all modifications targeting `nativapp`. Before contributing to frontend code, review the eight skills mandated by `nativapp/CLAUDE.md` (`rn-architecture`, `rn-clean-code`, `rn-data-fetching`, `rn-forms`, `rn-styling`, `rn-verification`, `react-doctor`, `rn-stability`). Place mocks in `*.mock.ts`, factories in `*.factory.ts`, use `jest.spyOn` with `restoreAllMocks()`, no `any`, and no `as unknown as` assertions.

## 1. User Journey

```mermaid
flowchart TD
  A[Central FAB Button] --> B[QuickActionsModal: Join Live Action]
  B --> C[LiveEvent Screen]
  C --> D{Location Permission?}
  D -->|Denied| E[Banner: Location permission required]
  D -->|Granted| F[Fresh GPS coordinates]
  F --> G[GET /events: 2 km radius, timestamp window]
  G --> H[Client Filtering: Active & Sufficient Remaining Time]
  H --> I[OSRM Walking Durations]
  I --> J{Results Available?}
  J -->|None| K[Notice: No live events near you]
  J -->|>= 1| L[List: Top 3 joinable + full events greyed-out]
  L --> M[POST /participate]
  M --> N[My Event Section: Route polyline & remaining time]
```

## 2. File Organization

Follows repository conventions (`src/api/event/hooks/use-*.ts`, `*.utils.ts`, screens exported via `@/screens` index).

| Action | File | Role |
| :--- | :--- | :--- |
| Create | `src/api/event/live-events.utils.ts` | Constants, haversine distance, client filtering and joinable/full partitioning (pure functions) |
| Create | `src/services/routing.service.ts` | OSRM pedestrian client: batch durations, polyline geometry, rate-limiting queue, cache, fallback |
| Create | `src/hooks/use-current-position.ts` | On-demand fresh location polling (`refresh()`) and permission state handling |
| Create | `src/api/event/hooks/use-nearest-live-events.ts` | Orchestration hook: location, queries, filtering, routing, and partitioning |
| Create | `src/screens/event/LiveEventScreen.tsx` & `src/screens/event/hooks/use-live-event-screen.ts` | Unified live event screen and state hook |
| Create | `src/components/event/live/`: `LiveCandidateCard.tsx`, `LiveFullEventsSection.tsx`, `LiveMyEventSection.tsx`, `LiveRouteMap.tsx` | Specialized UI sub-components |
| Create | `src/api/event/hooks/use-has-live-participation.ts` | Computes `hasLiveParticipation`: evaluates active attendances and organized events (D20) per D1; reads React Query cache |
| Edit | `src/navigation/components/QuickActionsModal.tsx` | Props `onSelectLive` and `hasLiveParticipation`; renders third action |
| Edit | `src/navigation/MainAppNavigator.tsx` | Handler `navigation.navigate('LiveEvent')`; passes `hasLiveParticipation` |
| Edit | `src/navigation/stacks/MainStack.tsx` | Declares `LiveEvent: undefined` route in `MainStackParamList` and router stack |
| Edit | `src/screens/index.ts` | Exports `LiveEventScreen` |
| Edit (Tests) | `src/navigation/components/__tests__/QuickActionsModal.test.tsx`, `src/navigation/__tests__/MainAppNavigator.test.tsx` | Update test suites to accommodate required props |
| Milestone P4 | `src/hooks/use-live-sharing.ts`, `src/hooks/use-live-organizer-positions.ts`, `src/api/live/live.api.ts` | Opt-in location sharing and organizer map tracking |

## 3. Types and Constants

```ts
// src/api/event/live-events.utils.ts
export const LIVE_SEARCH_RADIUS_M = 2000;
export const LIVE_SEARCH_LIMIT = 30; // Gateway clamps above 100 (ADR-Pagination Section 3)
export const LIVE_START_LOOKBACK_MS = 24 * 60 * 60 * 1000;
export const LIVE_MIN_USEFUL_PRESENCE_MS = 15 * 60 * 1000; // Decision Q5
export const LIVE_MAX_WALK_S = 30 * 60; // Decision Q4
export const LIVE_MAX_JOINABLE = 3;
export const LIVE_MAX_FULL_SHOWN = 2; // Decision Q6
export const LIVE_MAX_ROUTING_CANDIDATES = 8;
export const WALKING_SPEED_MPS = 1.25; // Fallback speed measured 2026-11-07
// Milestone P4
export const LIVE_ARRIVAL_RADIUS_M = 50; // Client-side arrival threshold on raw GPS (D17)
export const LIVE_POSITION_STALE_MS = 120 * 1000; // Organizer prunes stale points after 2 min

/** D19: Capacity <= 0 treated as unlimited */
export function isEventFull(event: Pick<AppEvent, 'maxParticipants' | 'currentParticipants'>): boolean {
  return event.maxParticipants > 0 && event.currentParticipants >= event.maxParticipants;
}

export type LiveCandidateAvailability = 'JOINABLE' | 'FULL';

export interface LiveEventCandidate {
  event: AppEvent;
  distanceMeters: number;
  walkSeconds: number;
  availability: LiveCandidateAvailability;
  /** true when OSRM is unreachable: duration estimated via straight-line speed. */
  isEstimated: boolean;
}

export interface LiveEventsResult {
  joinable: LiveEventCandidate[]; // Sorted by walkSeconds ascending, max LIVE_MAX_JOINABLE
  full: LiveEventCandidate[]; // Max LIVE_MAX_FULL_SHOWN
}

export type LiveScreenStatus =
  | 'locating'
  | 'searching'
  | 'ready'
  | 'empty'
  | 'permission_denied'
  | 'error';
```

```ts
// src/services/routing.service.ts
export interface Coordinates { latitude: number; longitude: number }

export interface WalkingRoute {
  distanceMeters: number;
  durationSeconds: number;
  geometry: Coordinates[]; // For <Polyline>
}

export interface WalkingDurations {
  durationsSeconds: (number | null)[];
}

export interface RoutingService {
  fetchWalkingDurations(origin: Coordinates, destinations: Coordinates[], signal?: AbortSignal): Promise<WalkingDurations>;
  fetchWalkingRoute(origin: Coordinates, destination: Coordinates, signal?: AbortSignal): Promise<WalkingRoute>;
}
```

## 4. Search Query Configuration

Route: `GET /events` via `eventApi.getEvents` in a dedicated single-page query hook `use-nearest-live-events`:

| Parameter | Value | Rationale |
| :--- | :--- | :--- |
| `area` | center: current coordinates; `radiusMeters`: 2000 | D2 |
| `statuses` | `[EVENT_STATE_PUBLISHED, EVENT_STATE_IN_PROGRESS]` | Unautomated transitions leave active events in `PUBLISHED` |
| `startDateFrom` | `now - 24h` (ISO 8601) | Excludes stale unclosed `PUBLISHED` events |
| `startDateTo` | `now` (ISO 8601) | Guarantees event has already started |
| `endAtFrom` | `now` (ISO 8601) [Milestone P3+] | Server-side end date filtering; client filters prior to P3 |
| `onlyAvailable` | `false` | Bypasses incomplete server capacity filter |
| `excludeBlockedUsers` | `true` | Security: hides mutual blocks |
| `excludeParticipatedByMe`, `excludeCreatedByMe` | `true` | Displayed separately in "My Event" section |
| `page`, `limit` | `1`, `30` | Gateway clamping ceiling |

Serialization passes the parameter object directly to Axios query parameters matching Explore screen conventions. Unknown parameters are ignored safely by gateway `ValidationPipe`.

## 5. Client Selection Logic

Implemented in `live-events.utils.ts`:

1. Filter for `isEventLive(event, now)` **and** `endAt > now` **and** status neither `CANCELLED` nor `FINISHED` **and** non-null `location`. Export as `isEventJoinableLive`.
2. Sort candidates by straight-line distance ascending, retain top `LIVE_MAX_ROUTING_CANDIDATES`.
3. Query OSRM pedestrian durations (batch table query). On network failure: calculate `distance / WALKING_SPEED_MPS` with `isEstimated = true`.
4. Discard candidates where `walkSeconds > LIVE_MAX_WALK_S`.
5. Discard candidates where `endAt - now < walkSeconds * 1000 + LIVE_MIN_USEFUL_PRESENCE_MS`.
6. Partition availability: `FULL` if `isEventFull(event)`, otherwise `JOINABLE`.
7. Sort partitions by `walkSeconds` ascending; slice to `LIVE_MAX_JOINABLE` and `LIVE_MAX_FULL_SHOWN`.

## 6. Screen Mockups

```text
Central Button: Quick Actions Modal
+------------------------------------------+
| QUICK ACTIONS                        x   |
| What would you like to do?               |
|                                          |
| [+]  Create                              |
|      Organize an event or publish a post |
|                                          |
| [=]  Manage                              |
|      My events, participations           |
|                                          |
| [>]  Join Live Event                     |
|      Ongoing missions happening near you |
+------------------------------------------+
```

When `hasLiveParticipation` is true: title displays "My Live Event", subtitle "View route and remaining time".

```text
LiveEvent Screen (MainStack root, full screen, zero tab bars)
+------------------------------------------+
| <  Live Events                           |
+------------------------------------------+
| MY EVENT (Current active attendance)     |
|  Riverbank Cleanup           LIVE        |
|  Ends in 1h 20m - 42 volunteers          |
|  [ Walking Route ] [ Details ] [ My Events ] |
+------------------------------------------+
| AROUND ME (Within 2 km walking distance) |
|  1. Food Distribution       8 min  12/20 |
|  2. Bike Repair Workshop   14 min   9/10 |
|  3. Community Gardening    19 min   3/15 |
|                                          |
| Other Events (Full)                      |
|  -  Solidarity March       11 min  25/25 |
+------------------------------------------+
```

## 7. Routing Service Details (OSRM)

| Specification | Configuration |
| :--- | :--- |
| Endpoint Host | `https://routing.openstreetmap.de/routed-foot` (never `router.project-osrm.org`) |
| Coordinate Sequence | URL and GeoJSON geometry follow **longitude,latitude** order: map coordinates to `{ latitude, longitude }` |
| Durations | Single query to `table` service with `sources=0&annotations=duration` |
| Route Geometry | Single query to `route` service with `overview=full&geometries=geojson` for selected event |
| Rate Limiting | Serial queue with minimum 1.1s delay between outbound calls |
| Request Header | `User-Agent` identifying the application per OSM usage policy |
| Cache TTL | 60 seconds keyed on `(roundedOrigin, destination)` |
| Fallback | Straight-line distance / `WALKING_SPEED_MPS` with `isEstimated = true` flag in UI |

## 8. Opt-In Location Sharing (Milestone P4)

**Participant Workflow**:
- Toggle switch "Share my location with the organizer" on event map, **disabled by default**, displaying explicit consent text: *"Share my location with the organizer until I arrive. Approximate location (~100m grid), visible only to organizer, never stored persistently."*
- Activation: calls `PUT /live/events/:eventId/sharing`; on success, starts `Location.watchPositionAsync` at 30s intervals.
- **Client-Side Arrival Detection** (D17): checks distance between raw GPS coordinates and event coordinates; when `<= LIVE_ARRIVAL_RADIUS_M`, stops sharing with reason `ARRIVED`. Raw GPS is never transmitted over the network.
- Otherwise, coordinates are **rounded to 3 decimal places** (~111m latitude, 73m longitude in Paris) before sending via `socket.emit('live.position', { eventId, latitude, longitude })`.
- Automated teardown: destination reached, receiving `live.sharing_stopped`, app backgrounding (`AppState`), leaving event, event termination, or screen unmount. Invokes `DELETE /live/events/:eventId/sharing?reason=<ARRIVED|STOPPED|LEFT>`.
- Foreground execution only: no background location permissions requested.

**Organizer Workflow**:
- In `EventManagementScreen` (participants tab), an interactive map displays markers received from `live.positions_updated`.
- Stale coordinates older than `LIVE_POSITION_STALE_MS` (120s) are automatically pruned from the map view.

## 9. Testing Standards

- `live-events.utils.test.ts`: Unit test every stage of selection rules, edge cases (missing `endAt`, expired `IN_PROGRESS`, `CANCELLED` within time window, boundary capacities, unreachable destinations).
- `routing.service.test.ts`: OSRM response parsing, coordinate tuple inversion, null durations, queue throttling, cache hit/miss, network fallback.
- `use-nearest-live-events.test.tsx`: Hook state lifecycle with mocked React Query client, unmount cancellation.
- `use-has-live-participation.test.tsx`: Live attendance vs live hosting, cancelled events.
- `LiveEventScreen`: Render tests for all `LiveScreenStatus` states.
- `QuickActionsModal`: Verification of conditional rendering based on `hasLiveParticipation`.

## 10. Acceptance Criteria

- When no active events exist within 2 km: "No live events near you" message renders.
- With 3 joinable events and 1 full event: renders 3 cards sorted by walking time ascending, and 1 greyed-out card without join button.
- Events ending before estimated arrival plus 15 min are excluded.
- When OSRM is offline: results render with "estimated" indicator.
- When location permission is denied: displays permission message, zero network requests dispatched.
- Joining an event optimistically increments attendee count and promotes event to "My Event" section.
