# Monorepo Structure (NPM Packages)

A microservice architecture raises a major question: how do you share business code (for example the type of an event, validation logic, filtering rules) between `ms-event`, `outbox-event` and `post-processor-event` without duplicating it across 3 repositories?

Volontariapp answers with a **central monorepo** hosted in the [**npm-packages**](https://github.com/Volontariapp/npm-packages) repository.

## Sharing by "Domain"

In the [C2](C2-Containers.md) diagram, the `domain_npm` component belongs to the **shared** scope.
It contains business packages (for example `@volontariapp/domain-event`) that encapsulate the domain logic.

### What is a "domain package"?
A domain package (for example `packages/domain-event`) is not a server and does not run on its own. It is a plain Node.js/TypeScript library that defines, for its domain:
- **Entities** and **models** (TypeORM models for PostgreSQL, or Neo4j mappings for `domain-social`).
- **Value objects** (for example `EventLocation` in `domain-event`).
- **Business services** (pure business logic).
- **Repositories**: concrete repositories (for example `PostgresEventRepository` in `domain-event`, Neo4j repositories in `domain-social`) that the microservice and its runners instantiate on their own database connection.

### How is it consumed?
The API microservice and the runners (outbox, worker, post-processor) of a domain install the package as a regular dependency with `yarn` (for example `yarn add @volontariapp/domain-event`).

**Benefits:**
- **DRY (Don't Repeat Yourself)**: the validation of a field or a calculation is written only once.
- **Consistency**: background workers use exactly the same data structures as the API microservice. If a field is added to an entity, TypeScript ensures that every part of the asynchronous chain stays aligned.

## Layout of the `npm-packages` Repository

The repository also contains all the cross-cutting utilities of the Volontariapp internal framework:

```text
npm-packages/
├── packages/
│   │  # Domains (one per business microservice)
│   ├── domain-user/       # User domain logic (badges, impact score, account deletion)
│   ├── domain-event/      # Event domain logic
│   ├── domain-post/       # Post domain logic (posts, comments, media)
│   ├── domain-social/     # Social domain logic (Neo4j graph)
│   ├── domain-storage/    # Files: entities, lifecycle, attachment rules, PostgreSQL repository
│   ├── domain-ranking/    # Ranking: models, repositories, pure scoring services
│   │  # Contracts and messaging
│   ├── contracts/         # Generated and shared gRPC contracts and web DTOs (frontend compatible)
│   ├── contracts-nest/    # NestJS integration of the gRPC contracts
│   ├── messaging/         # Job (BullMQ) and event (Redis Streams) types, saga gather registry
│   ├── shared/            # Shared enums (including `Streams`), global utilities, scoring calculator
│   │  # Microservice internal framework
│   ├── outbox/            # Core of the Transactional Outbox pattern (polling, retry)
│   ├── workers/           # BullMQ base classes (BaseWorker, job audit)
│   ├── post-processors/   # Base classes of Redis Streams consumers (circuit breaker, DLQ)
│   ├── database/          # Common entities and models (outbox, audit), PostgreSQL / Neo4j utilities
│   ├── bridge/            # Database connection providers
│   ├── bridge-nest/       # NestJS integration of bridge (TypeORM)
│   ├── config/            # Centralized configuration system (env vars)
│   ├── errors/            # Central error registry (HTTP / gRPC codes)
│   ├── errors-nest/       # NestJS exception filters
│   ├── validation-nest/   # NestJS validation utilities
│   ├── health-check/      # Connection health checks
│   ├── health-check-nest/ # NestJS wrapper of health-check
│   ├── logger/            # Shared logger, personal data masking, trace correlation
│   ├── monitoring/        # Observability (OpenTelemetry)
│   ├── auth/              # Authentication (access and internal tokens, gRPC guard)
│   ├── crypto/            # Encryption, hashing, token generation
│   │  # File storage
│   ├── storage-client/    # NestJS gRPC client for ms-storage (ConfirmFileAttachment)
│   ├── storage-pipeline/  # S3 client, POST signing, magic bytes, clamd scanner, image transformation
│   │  # Tooling
│   ├── eslint-config/     # Shared ESLint configuration (flat config)
│   └── testing/           # Test utilities
└── ci-tools/              # Git submodule for CI/CD tooling and local infrastructure
```

## Moderate Coupling (Trade-off)

- In strict microservice theory, sharing code is often discouraged ("shared nothing") so that a library change cannot break every service.
- **The Volontariapp compromise**: shared code stays within **well-defined boundaries**. `ms-user` does not use `@volontariapp/domain-event`. Sharing is vertical (API, worker and post-processor of the same domain) rather than horizontal. Technical libraries (`@volontariapp/outbox` and the like) act as a versioned and tested internal framework.

---

## The CI/CD Propagation Cycle and the STOP Rule

In a multi-repo architecture, shared dependencies require strict discipline. A consumer (`ms-*`, `api-gateway`, runners) must not be modified until the upstream package version has actually been built and published by CI.

### 1. The cascade from `proto-registry` (gRPC contracts)

`proto-registry` is the single source of truth for the Protobuf gRPC contracts. Microservices do not consume raw `.proto` files: they consume the generated TypeScript packages `@volontariapp/contracts` and `@volontariapp/contracts-nest`.

```mermaid
sequenceDiagram
    autonumber
    participant DEV as Developer / agent
    participant PROTO as proto-registry
    participant CI_PROTO as GitHub Actions CI (proto)
    participant NPM as npm-packages
    participant CI_NPM as GitHub Actions CI (npm)
    participant REG as npm registry
    participant CONSUMER as Microservices (ms-*, api-gateway)

    DEV->>PROTO: 1. Edit the contracts (.proto), check buf lint and buf breaking
    DEV->>DEV: 2. STOP (wait for push / merge)
    PROTO->>CI_PROTO: 3. Push / merge on main
    CI_PROTO->>NPM: 4. Generate the TS code and automatically open a PR in npm-packages
    Note over NPM,CI_NPM: 5. Review and merge the generated PR in npm-packages
    NPM->>CI_NPM: 6. Merge on main (or snapshot on the PR)
    CI_NPM->>REG: 7. Publish @volontariapp/contracts@<version>
    Note over DEV,CONSUMER: 8. RESUME: only now can the microservices be updated
    CONSUMER->>REG: 9. yarn up @volontariapp/contracts@<version>
    DEV->>CONSUMER: 10. Adapt the gRPC controllers and clients
```

### 2. The direct cycle in `npm-packages`

When a change targets a package of `npm-packages` directly (for example `messaging`, `shared`, `domain-user`, `database`):

1. **Local edit**: changes are made only in `npm-packages/packages/<package-name>/`.
2. **Local build**: validated with `yarn build` and `yarn test` in `npm-packages`.
3. **Changeset**: create the versioning entry with `yarn changeset add`, then apply the bump with `yarn changeset version`, once per branch (CI checks that `CHANGELOG.md` contains the version in `package.json`).
4. **STOP**:
   - The developer or agent **stops immediately**.
   - Consumer microservices must not be touched.
   - No attempt to build consumers ahead of time and no type workarounds (`as unknown as Type`, `any`, `@ts-ignore`).
   - The code is pushed to a branch and a pull request is opened.
5. **CI publication** (public npm registry, `registry.npmjs.org`):
   - On the PR, GitHub Actions publishes a **snapshot version** `<version>-snap-<short sha>` under the `next` dist-tag (for example `@volontariapp/messaging@2.17.1-snap-a1b2c3d`) and lists it in a PR comment.
   - On merge to `main`, CI publishes the **final release**.
6. **Resuming work in the consumers**:
   - Once CI has published the version, move to the consumer microservice.
   - Update the dependency: `yarn up @volontariapp/<package>@<snapshot-version>` (or the final version). Snapshot versions must not be merged into a consumer's `main` (the `validate-package-versions` action of `ci-tools` rejects them).
   - Adapt the consumer code with real types checked by the TypeScript compiler.
