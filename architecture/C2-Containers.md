# C2 - Containers (Inside the Black Box)

The "Containers" level breaks the Volontariapp backend down into its main infrastructure and runtime building blocks.

The architecture combines **loosely coupled microservices** with an **event-driven** approach. Each domain (for example user, event, post) has its own isolated runtime stack, and all domains share a common message bus.

## The Paradigm: "Isolated" vs "Shared"

A core rule of the Volontariapp architecture is the distinction between what a domain owns (isolated) and what binds the platform together (shared).

### 1. The isolated scope (anatomy of a domain)
Apart from a few special cases, every business domain has a standardized and **fully isolated** runtime stack: its own Git repository, its own Node.js process, and no shared memory or database. Six domains follow this model: `user`, `event`, `post`, `social`, `storage` and `ranking`. For a domain `<d>`, the stack contains:
- **The API microservice (`ms-<d>`)**: exposes gRPC contracts and runs the business logic.
- **The database (PostgreSQL)**: each domain has its own relational database.
- **The outbox runner (`outbox-<d>`, repository `outbox-runners`)**: a lightweight Node.js daemon that pushes the jobs and events persisted in the database to Redis.
- **The worker (`worker-<d>`, repository `workers-runners`)**: runs the domain's heavy asynchronous tasks (BullMQ jobs).
- **The post-processor (`post-processor-<d>`, repository `post-processors-runner`)**: consumes Redis Streams to complete sagas or clean up.

**Exceptions (specific domains):**
- **Social domain (`ms-social`)**: same structure (PostgreSQL, outbox, worker, post-processor), plus its own **Neo4j** database for graph data (follows, participations, recommendations).
- **Storage domain (`ms-storage`)**: same standard structure, plus **S3** object storage (MinIO) and the **ClamAV** antivirus scanner (`clamd`). `ms-storage` is the sole owner of files: other domains only handle `file_id` values. The client sends the bytes directly to S3 through a signed URL, into a private quarantine bucket; `worker-storage` runs the scan, then the file is published. A Kubernetes `CronJob` (`ms-storage-purge`) periodically writes a `storage.cleanup_files` job that `worker-storage` executes. Details: [File storage](../stockage-fichiers/README.md).
- **Ranking domain (`ms-ranking`)**: same standard structure. It computes, in the background, a personalized ranking of events and posts (structural score plus the optional **Jev** semantic scorer from TypeSafe AI, enabled by `RANKING_JEV_ENABLED`). The read path makes no outbound calls: every call to other services is made by `worker-ranking`. Details: [Personalized ranking](../matching/README.md).
- **WebSocket domain (`ws-service`)**: has its own PostgreSQL database (scatter-gather state) and its own `outbox-ws`. It has **no** worker and no external post-processor: it consumes Redis Streams itself. It also has a **dedicated Redis** (`db_redis_ws`) in addition to the shared Redis, used for its ephemeral session state.

### 2. The shared scope
These components are the common infrastructure that lets domains communicate without tight coupling:
- **Redis (shared)**: the main message broker and the only shared data infrastructure. It hosts the **BullMQ** queues (for workers) and the **Redis Streams** (for events and post-processors).
- **Business code (`domain_npm`)**: hosted in the `npm-packages` monorepo, it ensures that all isolated services of a domain speak the same business language (entities, value objects, repositories). The published domains are `domain-user`, `domain-event`, `domain-post`, `domain-social`, `domain-storage` and `domain-ranking`.
- **Observability**: in the cluster, each service exports its traces over OTLP to the Datadog agent; locally, `ci-tools/docker-compose.yml` provides an OpenTelemetry collector, Jaeger and a Datadog agent. Logs go through `@volontariapp/logger`, which masks personal data and injects trace identifiers.

## Container Diagram (C2)
```mermaid
flowchart TD
    user(["Mobile client (nativapp)"])

    subgraph backend ["Volontariapp backend"]

        api_gateway["API Gateway (NestJS)"]

        subgraph ws_domain ["WebSocket domain (exception)"]
            ws_service["WS Service (Socket.io)"]
            outbox_ws["Outbox runner"]
            db_pg_ws[("PostgreSQL")]
            db_redis_ws[("Redis (dedicated WS)")]
        end

        subgraph domain_std ["Standard domains (user, event, post, ranking)"]
            ms_std["API microservice (gRPC)"]
            outbox_std["Outbox runner"]
            worker_std["Workers"]
            pp_std["Post-processors"]
            db_pg_std[("PostgreSQL")]
        end

        subgraph domain_social ["Social domain (exception)"]
            ms_social["API microservice (gRPC)"]
            outbox_social["Outbox runner"]
            worker_social["Workers"]
            pp_social["Post-processors"]
            db_pg_social[("PostgreSQL")]
            db_neo4j[("Neo4j")]
        end

        subgraph domain_storage ["Storage domain (exception)"]
            ms_storage["API microservice (gRPC)"]
            outbox_storage["Outbox runner"]
            worker_storage["Workers (scan, purge)"]
            pp_storage["Post-processors"]
            db_pg_storage[("PostgreSQL")]
            s3[("S3 / MinIO")]
            clamd["ClamAV"]
        end

        subgraph shared_infra ["Shared infrastructure"]
            db_redis[("Redis (shared streams and queues)")]
        end

        %% --- Force vertical alignment ---
        db_pg_ws ~~~ db_redis
        db_pg_std ~~~ db_redis
        db_neo4j ~~~ db_redis
        db_pg_storage ~~~ db_redis
    end

    jev["Jev (TypeSafe AI, semantic scorer)"]

    %% --- 1. Inbound traffic ---
    user -- "HTTPS and WSS" --> api_gateway
    user -- "Direct upload (signed URL)" --> s3

    %% --- 2. Internal routing (gateway) ---
    api_gateway -- "WSS (proxy)" --> ws_service
    api_gateway -- "gRPC" --> ms_std
    api_gateway -- "gRPC" --> ms_social
    api_gateway -- "gRPC" --> ms_storage

    %% --- 3. Isolated persistence (top-down) ---
    ws_service -- "ACID transaction" --> db_pg_ws
    ws_service -- "Session storage" --> db_redis_ws
    ms_std -- "ACID transaction" --> db_pg_std
    ms_social -- "ACID transaction" --> db_pg_social
    ms_social -- "Cypher queries" --> db_neo4j
    ms_storage -- "ACID transaction" --> db_pg_storage
    worker_storage -- "Read / scan" --> s3
    worker_storage -- "Scan" --> clamd
    worker_std -- "Semantic scoring (ranking)" --> jev

    %% --- 4. Outbox polling (local) ---
    outbox_ws -. "Poll events" .-> db_pg_ws
    outbox_std -. "Poll jobs | events" .-> db_pg_std
    outbox_social -. "Poll jobs | events" .-> db_pg_social
    outbox_storage -. "Poll jobs | events" .-> db_pg_storage

    %% --- 5. Shared message bus (Redis) ---
    outbox_ws -- "Push events" --> db_redis
    outbox_std -- "Push jobs | events" --> db_redis
    outbox_social -- "Push jobs | events" --> db_redis
    outbox_storage -- "Push jobs | events" --> db_redis

    ws_service -- "Consumes streams" --> db_redis
    worker_std -- "Pull jobs" --> db_redis
    pp_std -- "Consumes streams" --> db_redis
    worker_social -- "Pull jobs" --> db_redis
    pp_social -- "Consumes streams" --> db_redis
    worker_storage -- "Pull jobs" --> db_redis
    pp_storage -- "Consumes streams" --> db_redis
```

## The Role of the API Gateway

The **API Gateway** is the only application component exposed to the Internet (through the Kubernetes ingress).
It protects the internal system by handling two main flows:

### 1. Synchronous communication (HTTP to gRPC)
1. It reads the access token: an RS256 JWT issued at login by `ms-user` (`AuthService` in `@volontariapp/domain-user`, signing through `@volontariapp/auth`) and verified by the gateway. No third-party identity provider was found in `api-gateway/src`.
2. It validates authentication and creates a signed **internal token**, attached to the gRPC metadata (`x-internal-token`).
3. It routes the request to the right microservice (`ms-user`, `ms-event`, and so on) over **gRPC**.

### 2. The WebSocket proxy (WS to WS)
`ws-service` is not exposed directly to the Internet.
1. The API Gateway intercepts WebSocket upgrade requests (to `/socket.io`, or `/api/v1/socket.io`).
2. It validates the access token (JWT).
3. If it is valid, it creates an **internal token** and adds it to the proxied request headers (`x-internal-token`).
4. It proxies the connection to `ws-service`.

> [!NOTE]
> `ws-service` therefore leaves user authentication to the gateway. It only has to verify the internal token cryptographically (no database call) to authorize the client and track its socket. gRPC calls work on the same principle.

---

## Network Matrix and Internal Ports

Pod-to-pod communication follows a fixed port map, enforced by Network Policies:

| Service / component | Protocol | Internal port | Description and role |
| :--- | :--- | :--- | :--- |
| **Traefik ingress** | HTTP / HTTPS | `80` / `443` | Single entry reverse proxy (Cloudflare TLS). |
| **API Gateway** | HTTP / WSS | `3000` | Listening port of the gateway pod (behind Traefik). |
| **Business microservices** | gRPC | `3000` | Binary RPC between services (Protobuf). Each service also has an HTTP port (`PORT`) for health checks. |
| **PostgreSQL databases** | TCP / SQL | `5432` | One dedicated, isolated database per microservice. |
| **Neo4j (ms-social)** | Bolt | `7687` | Binary Cypher connection for the social graph. |
| **Redis (shared and WS)** | Redis protocol | `6379` | Streams broker, BullMQ queues and Pub/Sub adapter. |

### Local development ports

Locally (`ci-tools/docker-compose.yml` and the `config/default.config.json` files), each service keeps a separate HTTP health port (`/health`) and gRPC port:

| Service | HTTP `/health` | gRPC | PostgreSQL (docker-compose) |
| :--- | :--- | :--- | :--- |
| `api-gateway` | `3000` | not applicable (HTTP) | not applicable |
| `ms-user` | `3001` | `5001` | `5432` |
| `ms-post` | `3002` | `5002` | `5433` |
| `ms-event` | `3003` | `5003` | `5434` |
| `ms-social` | `3004` | `5004` | `5435` (Neo4j Bolt `7687`) |
| `ws-service` | `3005` | not applicable (WebSocket) | `5436` (dedicated Redis `6380`) |
| `ms-storage` | `3006` | `5006` | `5437` |
| `ms-ranking` | `3007` | `5007` | `5438` |

In the cluster, each gRPC service is exposed by a ClusterIP `Service` on port `80` (target port `3000`). `ms-user`, `ms-post`, `ms-event` and `ms-social` also have a headless `Service`: the gateway and the other services call them at `<service>-headless:3000` so that gRPC connections are spread across replicas, while `ms-storage`, `ms-ranking` and `ws-service` are called at `<service>:80` (see the `MS_*_URL` variables in `deploy/apps/base/api-gateway/deployment.yaml`).

---

## Kubernetes Resource Requests and Limits

CPU and memory requests and limits are set per container in the `deploy` repository (`apps/base/<service>/deployment*.yaml`). They are tuned from load test measurements and differ by component (for example, the API Gateway and microservice API containers request `250m` CPU and `128Mi` memory, while the `ms-user` outbox runner requests `10m` and `32Mi`). Refer to the manifests for current values rather than to a copy in this document.

---

## Security and Least Privilege: the Internal Token

To prevent any bypass of the API Gateway and to propagate identity securely:
1. **No direct external access:** no microservice (`ms-user`, `ms-event`, and so on) is reachable from outside the cluster. Only the API Gateway has an ingress route.
2. **Internal token creation:** when an HTTP/REST or WSS request reaches the gateway, it validates the session JWT and creates an internal token, a JWT signed with RS256 (`signInternal` in `@volontariapp/auth`). When the reuse window is configured (`internalTokenReuseSeconds`), the same internal token is returned for the same identity during that window instead of being signed again.
3. **Token content:** the verified user identifier (`id`) and role (`role`), plus standard JWT claims (`jti`, `iat`, `exp`).
4. **Validation in the microservice:** gRPC controllers verify the token with the NestJS `GrpcInternalGuard` (`@volontariapp/auth`). A request without a token, or with an invalid one, is rejected with an unauthorized error (`MISSING_INTERNAL_TOKEN` or `INVALID_INTERNAL_TOKEN`). The guard is applied per controller method with `@UseGuards(GrpcInternalGuard)`, so each new RPC must declare it.

> [!TIP]
> Communication between the API Gateway and the microservices is **synchronous** (gRPC). When a microservice receives a request, it only performs fast business validation and a database write (with its outbox row), then answers the gateway. The heavy work is delegated to the asynchronous pipeline described at level **C3**.
