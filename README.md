# Volontariapp - Documentation

Official documentation of the Volontariapp architecture and its main features.

It has two parts: the **architecture** (C4 model, read from top to bottom, from the most macro to the most micro view) and the **feature folders** (one design per topic, with its progress status). The architecture pages and this index are in English; most detailed design pages inside the feature folders are still in French. To know what actually exists in the code, the code itself and the `volontariapp-*` skills of the [`meta`](https://github.com/Volontariapp/meta) repository are authoritative.

## Repository layout

```text
docs/
├── README.md                # This index
├── architecture/            # C4 model and monorepo structure
├── matching/                # Personalized ranking (ms-ranking)
├── stockage-fichiers/       # S3 upload, quarantine, scan, attachment (ms-storage)
├── badges/                  # Automatic awarding of the 13 badges
├── scoring/                 # Event points: formula, check-in, asynchronous credit, leaderboard
├── live-events/             # Join a live event: nearby search, walking route, position sharing
├── suppression-compte/      # Event rules when an account is deleted
├── post-processors/         # Design notes on the Redis Streams consumers
├── montee-en-charge/        # Going from 200 to 300 requests per second: measurements, analyses, implementation plan
├── optimisation-ecritures/  # Write round trips, outbox, idempotency: verified findings, measurements, plan in batches
├── coaching/                # Progress reports (Word) and related files
├── scripts/                 # Report generation tools
└── ci-tools/                # Git submodule (shared CI, local docker-compose)
```

## Architecture (C4 model)

1. **[C1 - System Context](architecture/C1-System-Context.md)**: the big picture of the system, its actors and its external systems (object storage, Jev).
2. **[C2 - Containers](architecture/C2-Containers.md)**: inside the box. The six domains (`user`, `event`, `post`, `social`, `storage`, `ranking`), the exceptions (Neo4j, S3 and ClamAV, WebSocket), the shared scope, the ports.
3. **[C3 - Async Patterns & Flows](architecture/C3-Async-Patterns-And-Flows.md)**: the engine room. Transactional outbox, job lifecycle, the `job_audit` SQL trigger, WebSocket scatter-gather, and the concrete flows built on them.
4. **[C4 - Deployment & Infrastructure](architecture/C4-Deployment-And-Infrastructure.md)**: the GitOps view. Kubernetes (K3s), ArgoCD, Sealed Secrets, Network Policies, layout of the `deploy` repository.
5. **[Monorepo & NPM structure](architecture/Monorepo-Structure.md)**: the `@volontariapp/*` packages, vertical sharing by domain, the publication cycle and the STOP rule.
6. **[ADR: Pagination convention](architecture/ADR-Pagination.md)** (French): page and limit, stable ordering, cap of 100 with clamping, legacy exception, batch reads, cursor reserved for `ms-ranking`.

## Features

The statuses of matching, stockage-fichiers, scoring, live-events and suppression-compte were re-checked against `origin/main` of the code repositories on 2026-12-02; the other rows are taken from each folder. The column says what is in the code, not what is deployed.

| Folder | Topic | Status |
| :--- | :--- | :--- |
| [matching](matching/README.md) | Personalized ranking of events and posts (`ms-ranking`, structural scoring, Jev, 206 fallback) | Implemented, including the `ws-service` part (RK-16) |
| [stockage-fichiers](stockage-fichiers/README.md) | Direct S3 upload, quarantine, ClamAV scan, attaching images to posts, events and avatars | Implemented, including the scan result publication and the periodic purge |
| [badges](badges/README.md) | Asynchronous awarding of the 13 badges and real-time notification | Implemented |
| [scoring](scoring/README.md) | Event points computed by formula (duration, attendance, registration order), organizer bonus, asynchronous credit flow, leaderboard | Implemented (calculator, attendance check-in, credit by `post-processor-user`, `GET /users/leaderboard`); some decisions still open |
| [live-events](live-events/README.md) | Join an ongoing event nearby (2 km area, walking route, shared screen), then reduced position sharing with the organizer | Tiers P1 to P4 merged |
| [suppression-compte](suppression-compte/README.md) | What happens to events when an organizer or a participant deletes their account | Design proposal, not implemented |
| [post-processors](post-processors/README.md) | Fan-out of the `user.deleted` streams, DLQ | Open decision |
| [montee-en-charge](montee-en-charge/README.md) | Going from 200 to 300 requests per second on the current machine: load ramp measurements, analyses (CPU, logs, OpenTelemetry, HPA, gRPC, Go or not), phased plan | Analysis and work log from 2026-11-09 and 2026-11-10; see the folder for the state of each workstream |
| [optimisation-ecritures](optimisation-ecritures/README.md) | Cost of writes (`database` foundation, outbox, post-processors, ms-social), 147 stuck events measured in production, plan in 13 batches of 3 hours | Analysis from 2026-11-10, partly implemented; see the folder for the state of each batch |

## Repository ecosystem

All services are hosted in the **[Volontariapp](https://github.com/Volontariapp)** GitHub organization.

### Entry points (gateways and clients)
- [**nativapp**](https://github.com/Volontariapp/nativapp): React Native mobile app (Expo).
- [**api-gateway**](https://github.com/Volontariapp/api-gateway): single HTTP/REST entry point, authentication, internal token creation, gRPC routing, WebSocket proxy.
- [**ws-service**](https://github.com/Volontariapp/ws-service): WebSocket service (real-time notifications, scatter-gather, live position sharing).

### Business microservices (synchronous, gRPC)
- [**ms-user**](https://github.com/Volontariapp/ms-user): identity, profile, badges, impact score, account deletion.
- [**ms-event**](https://github.com/Volontariapp/ms-event): missions and events, the core business domain.
- [**ms-post**](https://github.com/Volontariapp/ms-post): news feed, posts, comments.
- [**ms-social**](https://github.com/Volontariapp/ms-social): social graph (Neo4j), follows, participations, recommendations.
- [**ms-storage**](https://github.com/Volontariapp/ms-storage): files (signed URLs, metadata, attachment), sole owner of the bytes.
- [**ms-ranking**](https://github.com/Volontariapp/ms-ranking): personalized ranking of events and posts.

### Asynchronous infrastructure (event-driven)
- [**outbox-runners**](https://github.com/Volontariapp/outbox-runners): transactional extraction daemons from PostgreSQL to Redis, one per domain (`outbox-user`, `outbox-event`, `outbox-post`, `outbox-social`, `outbox-storage`, `outbox-ranking`, `outbox-ws`).
- [**workers-runners**](https://github.com/Volontariapp/workers-runners): background task fleet (BullMQ), one worker per domain (file scan and purge, ranking computation with the optional Jev semantic scorer, and so on).
- [**post-processors-runner**](https://github.com/Volontariapp/post-processors-runner): Redis Streams consumers, one per domain: saga completion, badges and points, file attachment.

### Tooling and deployment
- [**npm-packages**](https://github.com/Volontariapp/npm-packages): monorepo of the shared `@volontariapp/*` libraries (domains, contracts, messaging, internal framework).
- [**proto-registry**](https://github.com/Volontariapp/proto-registry): single registry of the Protocol Buffers contracts (gRPC source of truth).
- [**deploy**](https://github.com/Volontariapp/deploy): GitOps source of truth (Kubernetes, ArgoCD, infrastructure security).
- [**ci-tools**](https://github.com/Volontariapp/ci-tools): shared GitHub Actions workflows and actions, local docker-compose infrastructure.
- [**changelog-checker**](https://github.com/Volontariapp/changelog-checker): automated validation of versions and changelogs.
- [**traffic-simulator**](https://github.com/Volontariapp/traffic-simulator): traffic and real-time activity simulator, also used for load ramps.
- [**mcp-meta-indexer**](https://github.com/Volontariapp/mcp-meta-indexer): Rust MCP server that indexes the codebase for AI agents (manifest in `deploy`, not listed in its base kustomization).
- [**meta**](https://github.com/Volontariapp/meta): orchestration meta-repository (onboarding, local environment, agent skills, `AGENTS.md`).
