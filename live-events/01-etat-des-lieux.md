# 01 - Current State Assessment

> Condensed translation. The full original is in French: [01-etat-des-lieux.fr.md](01-etat-des-lieux.fr.md).

Audit conducted on 2026-11-07. Codebase findings include verified paths and line numbers. Inferences are explicitly noted.

## 1. Mobile Application (`nativapp`)

| Requirement | Existing Code | Location |
| :--- | :--- | :--- |
| User Geolocation | `useLocation()`: requests foreground permission on mount, **single reading** (`getCurrentPositionAsync`) | `nativapp/src/hooks/use-location.ts` |
| Central Action Button | Navigation bar tab `create`: the button (`AppIconsButton`, chevron) triggers `QuickActionsModal` rather than direct navigation | `nativapp/src/navigation/MainAppNavigator.tsx` |
| Quick Actions | Two actions: "Create" and "Manage". Handlers `onSelectCreate` and `onSelectManage` | `nativapp/src/navigation/components/QuickActionsModal.tsx:21-26`, `:189-243` |
| Root Stack | `MainStackParamList`: `MainTabs`, `EventDetail`, `Settings`, `Ranks`, `Badges`, `PublicProfile`, `StorageDebug`, `EventManagement` | `nativapp/src/navigation/stacks/MainStack.tsx:16-27` |
| Event Management Stack | `ManageEvents`, `ManageHub`, `EventForm`, `MyEvents`, `EventManagement`, `PostForm`, `MyPosts` | `nativapp/src/navigation/stacks/CreateEventStack.tsx:15-23` |
| Map Engine | `react-native-maps` 1.20.1, OpenStreetMap tiles (`UrlTile`), `AppMap`, `EventMapPrevue` | `nativapp/package.json:77`, `nativapp/src/components/map/AppMap.tsx`, `nativapp/src/screens/main/ExploreScreen.tsx` |
| Event Search Query | `useGetEvents(params)` backed by `useInfiniteQuery`; `params` is a `Partial<SearchEventsRequest>` | `nativapp/src/api/event/hooks/use-get-events.ts:12-41` |
| Event Model | `AppEvent`: `startAt`, `endAt` (ISO strings), `state`, `maxParticipants`, `currentParticipants`, `location?`, `organizerId?` | `nativapp/src/api/event/event.api.ts:29-54` |
| Date Formatting | `formatTimestamp`: string, `Date` or `{seconds}` converted to ISO. **Missing date falls back to current timestamp** | `nativapp/src/api/event/event.api.ts:62-71` |
| "Live Event" Rule | `isEventLive`: `now` falls between `startAt` and `endAt`, **or** status is `IN_PROGRESS`. **Zero state validation within date window**: `CANCELLED` or `FINISHED` events falsely evaluate as live | `nativapp/src/screens/event/manage-hub.utils.ts:54-61` |
| Live Participations | `ParticipatedScope = 'all' | 'live' | 'upcoming'` used in `ManageHub` | `nativapp/src/screens/event/manage-hub.utils.ts:8`, `nativapp/src/screens/event/ManageHubScreen.tsx:42` |
| Rendered Status | `PUBLISHED` events past scheduled end render as "Cancelled"; `IN_PROGRESS` renders as "In Progress" | `nativapp/src/components/event/event-status.utils.ts:33-40`, `:59-66` |
| Manual Start / Finish | Organizer triggers `IN_PROGRESS` or `FINISHED` in event detail modal | `nativapp/src/components/event/EventDetailsTab.tsx:217`, `:240`; `nativapp/src/components/event/ConfirmStateChangeModal.tsx:43`, `:54`; `nativapp/src/screens/event/EventManagementScreen.tsx:44-62` |
| Join / RSVP | `useUserSocialActions()`: `participate`, `unparticipate`, with optimistic count updates | `nativapp/src/screens/main/EventDetailScreen.tsx:192`, `:239-259` |
| WebSocket Relay | `socketService.connect(token)`: Socket.io, path `/api/v1/socket.io`, token passed as query param, refreshed on `connect_error`. Socket obtained via `getSocket()` | `nativapp/src/services/socket.service.ts:27-61`, `:111`; `nativapp/src/context/NotificationContext.tsx` |
| Search Parameters | Axios params carry `area` (object) and `statuses` (array), matching Explore screen queries | `nativapp/src/screens/main/hooks/explore-search.utils.ts:26-37`, `nativapp/src/api/client.ts:79` |
| Permission String | "We need your location to display nearby events."; `locationAlwaysAndWhenInUsePermission` declared without background usage | `nativapp/app.json:37-40` |
| Event Form Validation | Form accepts start dates starting from today 00:00 (permits past hour on same day); backend requires start prior to end | `nativapp/src/api/event/event.schema.ts:26-35`; `npm-packages/packages/domain-event/src/services/event.service.ts:81` |
| Inbound Handlers | Hook `useNotificationHandlers(socket, notify)` registers handlers and invalidates React Query caches (500ms debounce) | `nativapp/src/hooks/useNotificationHandlers.ts:36-71` |
| Route Calculation | **Not present** in `nativapp/src` nor `nativapp/package.json` | |

## 2. Event Search (Backend)

| Finding | Code Reference |
| :--- | :--- |
| REST route is `GET /events` (`listEvents`); applies social filter, queries `searchEvents` in gRPC, hydrates counts | `api-gateway/src/modules/event/controllers/queries/event/event.query-controller.ts:56-80`, `:187-193` |
| Gateway DTO exposes `area`, `statuses`, `startDateFrom`, `startDateTo`, `onlyAvailable`, `page`, `limit`. `startDateFrom`/`startDateTo` lack validators; `statuses` transformed to numbers | `api-gateway/src/modules/event/dto/request/search-events.request.dto.ts:13-111` |
| Global `ValidationPipe` configured with `{ transform: true }`, without `whitelist`: unknown query parameters are ignored, never rejected | `api-gateway/src/main.ts:71` |
| Gateway preserves ordering returned by `ms-event` | `api-gateway/src/modules/event/dto/response/search-events.response.dto.ts:16`; `event-participants.service.ts` (`enrichAll`) |
| REST request types are hand-authored in `contracts` (not proto-generated); proto CI ignores `src/gateway/` | `npm-packages/packages/contracts/src/gateway/event/request/search-events.request.ts:3-32`; `ci-tools/.github/workflows/proto-sync.yml:115` |
| Pagination: default 10, **100-item ceiling via clamping** (larger values clamped to 100) | `api-gateway/src/common/pagination/pagination.constants.ts`; `docs/architecture/ADR-Pagination.md` Section 3 |
| `SearchEventsQuery` (proto) defines 13 fields; next free index is **14** | `proto-registry/proto/volontariapp/event/event.query.proto` |
| `ms-event` converts `area` to lat, lng, radius and delegates to `searchAdvanced` | `ms-event/src/modules/event/controllers/queries/event.query.controller.ts:65-114` |
| `SearchAdvancedVO` accepts 14 positional parameters, ending with `excludedOrganizerIds` | `npm-packages/packages/domain-event/src/value-objects/search-advanced.value-object.ts:4-20` |
| Spatial query: `ST_DWithin` using **geography** type, radius in meters, sorted by `ST_Distance` ascending then `id` | `npm-packages/packages/domain-event/src/repositories/postgres-event.repository.ts:379-387` |
| State filtering: `event.state IN (...)` | `postgres-event.repository.ts:397-399` |
| Date filtering: **on `startAt` only** (`>=` and `<=`); **zero filtering on `endAt`** | `postgres-event.repository.ts:409-415` |
| `onlyAvailable` checks only `state = PUBLISHED`; **no capacity filtering** | `postgres-event.repository.ts:417-421` |
| Social filter is optional: defaults to scope `none`; `excludeBlockedUsers` hides mutual blocks | `api-gateway/src/modules/event/services/event-social-filter.service.ts:55-76` |
| Coordinates assigned via **asynchronous geocoding** in `worker-event` (`location` column nullable; failure trips saga to `FAILED`). Events lacking coordinates fail `ST_DWithin` | `proto-registry/proto/volontariapp/event/event.command.proto:14`; `workers-runners/worker-event/src/app.module.ts:92-95`; `domain-event/src/models/event.model.ts:38-44` |
| Newly created events immediately default to `PUBLISHED` | `ms-event/src/modules/event/transformers/event.transformer.ts:54` |

## 3. Registration & Capacity Rules

| Finding | Code Reference |
| :--- | :--- |
| `participateEvent` validates event existence and prevents duplicate signup. **Zero capacity checks, zero state checks** | `npm-packages/packages/domain-social/src/services/participation.service.ts:160-184` |
| `ms-event` does not count attendees. Gateway populates `currentParticipants` from `ms-social` (`CountEventParticipants`) with `+1` for organizer | `api-gateway/src/modules/event/services/event-participants.service.ts:17-19`, `:62-68` |
| If counting fails, error is logged and default `ms-event` value persists (defaults to 0, falsely rendering full event as available) | `event-participants.service.ts:55-60` |
| `maxParticipants` defaults >= 1 on creation. Legacy data may contain 0 (treated as unlimited). Adopted rule (D19): full means `maxParticipants > 0` and `currentParticipants >= maxParticipants` | `ms-event/.../create-event.command.dto.ts:44-46`; `api-gateway/src/test/unit/modules/ranking/ranking-helpers.unit.spec.ts:146` |
| No boolean RPC exists for "does user participate in event". Existing RPCs: `GetUserEvent`, `GetUserParticipateEvent` (paginated), `GetEventParticipants`, `CountEventParticipants` | `proto-registry/proto/volontariapp/social/social.services.proto:89-104`; `social.query.proto:119-122` |

## 4. Event Lifecycle States

| Finding | Code Reference |
| :--- | :--- |
| `EventState`: `UNSPECIFIED`, `DRAFT`, `PUBLISHED`, `IN_PROGRESS`, `FINISHED`, `CANCELLED` | `proto-registry/proto/volontariapp/event/event.proto:14-21` |
| `changeState` is **restricted to organizer or admin**; zero automated cron transitions | `npm-packages/packages/domain-event/src/services/event.service.ts:199-245` |
| Only background job updating state is `fallback-change-event-state` (`withFallback` replay when `ms-event` is offline) | `workers-runners/worker-event/.../fallback-change-event-state.handler.ts:36-37` |

**Architectural Consequence:** A `PUBLISHED` event never automatically transitions to `IN_PROGRESS` or `FINISHED`. Expired events remain `PUBLISHED` (client displays them as "Cancelled"). Search queries must therefore target timestamp windows and filter end dates client-side.

## 5. WebSockets

| Finding | Code Reference |
| :--- | :--- |
| `ws-service` authenticates **on connection handshake only** (Internal Token or Access Token), assigns socket to `userId` room, and terminates previous sockets of same user | `ws-service/src/gateways/app.gateway.ts:37-84` |
| Internal Token encapsulates verified user identity (`signInternal(user)`), propagating across gRPC metadata | `npm-packages/packages/auth/src/services/jwt.service.ts:118`; `grpc-metadata.helper.ts:15` |
| `ws-service` runs on an Express NestJS server instance (`NestFactory.create`, socket.io Redis adapter) | `ws-service/src/main.ts` |
| Zero inbound message handlers (`@SubscribeMessage`) exist in `ws-service/src` outside test fixtures | Code audit 2026-11-07 |
| Notification methods: `notifyUser(userId, type, payload)`, `broadcast`, `broadcastExcept` | `ws-service/src/gateways/notification.service.ts:15-45` |
| Active socket tracking via Redis `SocketManagerService` (key `ws_users`) | `ws-service/src/core/services/socket-manager.service.ts` |
| WebSocket contract registry defines server-to-client events only | `npm-packages/packages/messaging/src/websockets/index.ts` |
| Gateway WS proxy intercepts protocol upgrade, validates JWT, mints Internal Token, and proxies TCP stream | `api-gateway/src/modules/ws-proxy/ws-proxy.middleware.ts:39-46` |
| Logger masks credential keys (`password`, `token`, `email`) and patterns (email, JWT, Bearer). Coordinates are unmasked | `npm-packages/packages/logger/src/masking.ts:4-28` |

## 6. Production Network Topology

| Finding | Code Reference |
| :--- | :--- |
| Egress allowed from `api-gateway`: `ms-*` microservices, `ws-service`, DNS. **Direct Redis access is blocked** | `deploy/infrastructure/security/network-policies/overlays/prod/api-gateway.yaml:18-47` |
| Ingress allowed into `ws-service`: `api-gateway`, microservices, workers, post-processors. Egress: databases, **Redis** (`ws-service-redis` and `redis`), DNS | `deploy/infrastructure/security/network-policies/overlays/prod/ws-service.yaml:14-81` |

## 7. Demo Seed Data

Event seed selects start dates either **1 to 90 days in the past** or **1 to 180 days in the future**, with 2 to 5 hour durations: **never an ongoing live event** (`api-gateway/src/modules/system/services/event-seed.service.ts:95-106`). Coordinates are geocoded asynchronously by `worker-event`.

## 8. Pedestrian Walking Route Benchmarks (2026-11-07)

Identical route (2.3522, 48.8566 to 2.3376, 48.8606, Paris) queried with explicit User-Agent:

| Host | Distance | Duration | Avg Speed | Analysis |
| :--- | :--- | :--- | :--- | :--- |
| `router.project-osrm.org/route/v1/foot/...` | 1,140 m | 205.8 s | ~20 km/h | **Vehicle mode**: ignores `foot` profile |
| `routing.openstreetmap.de/routed-foot/route/v1/foot/...` | 1,256.5 m | 1,007.5 s | ~4.5 km/h | Pedestrian walking |

Fallback walking speed when OSRM is unreachable: **1.25 m/s** (~4.5 km/h).
Rate limit: Max 1 request per second to public OpenStreetMap demo servers with identifying User-Agent.
