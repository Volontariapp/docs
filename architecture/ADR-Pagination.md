# ADR: Pagination Convention

**Status: Accepted (2026-11-03).** Facts are cross-referenced by file; unverified assumptions are cataloged at the end of the document.

## Context

Platform API listings (events, posts, users, likes, subscriptions, participants) previously exhibited heterogeneous pagination behavior: varying caps across services, non-deterministic sorting (where successive pages could overlap), internal calls using `limit=1000` to load "everything", and N+1 roundtrips to hydrate list metadata (participant counts, likes summaries). This decision establishes a single, uniform standard.

## Decision

### 1. Page and Limit (Offset-Based) Pagination, 1-Indexed

The standard contract defines `page` (integer >= 1) and `limit` (integer >= 1). The gateway enforces `DEFAULT_PAGE = 1` and `DEFAULT_LIMIT = 10`.[^gw-constants] In `BaseRepository`, `paginate` normalizes inputs (page < 1 becomes 1; limit < 1 becomes 10; values exceeding the ceiling are clamped to the ceiling) and returns normalized values.[^base-repo]

### 2. Mandatory Stable Ordering with ID Tie-Breaking

Every paginated query must execute deterministic `ORDER BY` sorting ending with the primary identifier, preventing successive pages from overlapping or dropping records:

- `BaseRepository.paginate`: without explicit `options.order`, sorts on primary key columns (ASC).[^base-repo]
- `domain-event`: `searchAdvanced` tie-breaks by ID; `domain-post`: `createdAt DESC` then `id DESC`; `domain-social`: each paginated Cypher query enforces deterministic `ORDER BY` sorting.[^changelog]

All new paginated queries must terminate with an ID tie-breaker.

### 3. Gateway 100-Item Ceiling via Clamping (Not Rejection)

`MAX_LIMIT = 100`. Any requested `limit` exceeding 100 is clamped to 100 (`clampPaginationLimit`, `@PaginationLimit`): the request succeeds and the response specifies the effective limit applied. An invalid limit (non-integer or < 1) returns HTTP 400.[^gw-constants][^gw-decorators] Rationale: clients requesting 500 receive data rather than an error, preventing breaking changes for legacy mobile versions.

DTOs are constructed using the shared `src/common/pagination` gateway module (`createPaginationRequestDTO`, `createFlatPaginationQueryDTO`): no custom DTO may re-declare `page`, `limit`, or custom ceilings.[^gw-dto]

### 4. Legacy Exception: 500 Limit on Two Routes (Scheduled for Removal)

`LEGACY_MAX_LIMIT = 500` applies exclusively to `GET /api/v1/social/likes` and `GET /api/v1/users` (admin), because legacy builds of `nativapp` invoke them with `limit=500`.[^gw-constants][^gw-legacy] This exception is temporary: it will be removed (reverting to the 100 cap) once the platform minimum supported client version is established. No other route receives this exception.

### 5. Microservice-Side Ceiling: 1000 Current, Target 100

Microservices validate and enforce input bounds independently (defense-in-depth, as the gateway is not their sole consumer). Currently, `MAX_PAGINATION_LIMIT = 1000` across `ms-user`, `ms-event`, `ms-post`, and `ms-social`, with `MAX_PAGE_LIMIT = 1000` in `@volontariapp/database`, because legacy internal calls still request `limit=1000`.[^ms-caps] The target limit is 100, pending the "G3" PR that replaces internal list queries with batch ID lookups (Section 6). Until that PR is merged, microservice ceilings must not be lowered.

### 6. Batch Lookups Instead of Loops and Massive Pages

- `findByIds`: Maximum 100 IDs. `domain-event` silently ignores duplicates, empty entries, and IDs beyond `MAX_EVENT_IDS_PER_LOOKUP = 100` without throwing; `domain-user` ignores empty IDs and clamps to `MAX_USER_IDS_PER_LOOKUP = 100`; `ms-user` validates `MAX_USERS_BY_IDS = 100`.[^batch]
- Batch gRPC RPCs in `ms-social`: `CountEventParticipants` (max 100 `event_ids`, returns one entry per requested ID) and `GetPostsLikeSummary` (max 100 `post_ids`, includes caller-scoped `liked_by_me`).[^proto]
- Gateway route `POST /api/v1/social/likes-summary`: 1 to 100 unique `postIds`, returns HTTP 200. Exposed as a POST route to avoid unwieldy URLs containing 100 path IDs.[^gw-likes]

### 7. Explicit `pagination` Object in Responses; `total_count` Deprecated

Every paginated collection response includes a standard `pagination` object (`total`, `page`, `limit`, `totalPages`). Top-level `total_count` fields on event responses (`SearchEventsResponse`, `GetUserCreatedEventsResponse`, `GetUserParticipatedEventsResponse`, `GetUserWishedEventsResponse`) are deprecated in favor of `pagination.total` and preserved solely for wire format backwards compatibility (never removed without following the playbook `volontariapp-proto-contract-evolution`).[^proto-events]

### 8. Cursor-Based Pagination Reserved for `ms-ranking`

Personalized ranking relies on an opaque cursor `(listVersion, lastRank)` encoded in base64url, because the feed represents a versioned snapshot whose item ranks evolve (`DEFAULT_PAGE_LIMIT = 20`, `MAX_PAGE_LIMIT = 50` in `domain-ranking`).[^cursor] For posts and social subscriptions, evaluating offset versus cursor pagination remains an **open architectural decision**: offset pagination remains the standard pending that evaluation.

## Consequences

- Single consistent standard to follow and review: stable ordering, 100-item ceiling, graceful clamping, structured pagination metadata.
- Deep offset pagination exhibits performance degradation on massive datasets and concurrent writes; accepted for current data volumes and slated for review during cursor evaluations.
- Two tracked architectural debts: legacy 500 limit (tied to minimum app support) and 1000-item microservice caps (tied to PR G3).

## Verified References (origin/main as of 2026-11-03)

[^gw-constants]: `api-gateway/src/common/pagination/pagination.constants.ts`
[^gw-decorators]: `api-gateway/src/common/pagination/pagination.decorators.ts` and `clamp-pagination-limit.helper.ts`
[^gw-dto]: `api-gateway/src/common/pagination/pagination.request.dto.ts` and `flat-pagination.request.dto.ts`
[^gw-legacy]: `api-gateway/src/modules/social/dto/request/get-my-likes.request.dto.ts` and `api-gateway/src/modules/user/dto/request/list-users.request.dto.ts`
[^gw-likes]: `api-gateway/src/modules/social/controllers/queries/interaction/interaction.query-controller.ts` and `api-gateway/src/modules/social/dto/request/get-posts-like-summary.request.dto.ts`
[^base-repo]: `npm-packages/packages/database/src/core/base.repository.ts`
[^changelog]: `npm-packages/packages/database/CHANGELOG.md`
[^ms-caps]: `ms-user/src/common/dto/pagination.dto.ts`, `ms-event/src/modules/event/dto/common/pagination.dto.ts`, `ms-post/src/modules/post/dto/common/pagination.dto.ts`, `ms-social/src/common/dto/pagination.dto.ts`
[^batch]: `npm-packages/packages/domain-event/src/constants.ts`, `npm-packages/packages/domain-user/src/constants.ts`, `ms-user/src/modules/user/dto/request/query/get-users-by-ids.query.dto.ts`
[^proto]: `proto-registry/proto/volontariapp/social/social.query.proto` and `social.responses.proto`
[^proto-events]: `proto-registry/proto/volontariapp/event/event.responses.proto`
[^cursor]: `npm-packages/packages/domain-ranking/src/helpers/cursor.helpers.ts` and `src/constants/pagination.constants.ts`
