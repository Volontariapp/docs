# C4 - Deployment and Infrastructure (GitOps)

Volontariapp uses a centralized **GitOps** infrastructure. The [**deploy**](https://github.com/Volontariapp/deploy) repository is the single source of truth for the state of the cluster.

Changes to the production infrastructure are made through a pull request on the `deploy` repository rather than with manual `kubectl` commands. The ArgoCD controller then synchronizes the state of the Kubernetes (K3s) cluster.

## The "App of Apps" Architecture

The infrastructure is modular. ArgoCD deploys a root application that points to other applications (`infrastructure/argocd/bootstrap/` and `infrastructure/argocd/apps/prod/`):

```mermaid
graph TD
    subgraph "GitOps engine"
        Git["Git repo 'deploy'"] -- Webhook/Polling --> Argo["ArgoCD controller"]
    end

    subgraph "Core infrastructure"
        Argo --> CM["Cert-Manager"]
        Argo --> SS["Sealed Secrets"]
        Argo --> NP["Network Policies"]
        Argo --> TR["Traefik ingress"]
    end

    subgraph "Persistence layer (databases)"
        Argo --> PG["PostgreSQL (one database per microservice)"]
        Argo --> RD["Redis (shared and dedicated)"]
        Argo --> NJ["Neo4j graph DB"]
    end

    subgraph "Storage layer (files)"
        Argo --> MIO["MinIO (S3)"]
        Argo --> CLM["ClamAV (clamd)"]
    end

    subgraph "Observability"
        Argo --> DD["Datadog agent"]
    end

    subgraph "Application layer"
        Argo --> AG["API Gateway"]
        Argo --> MS["Microservices (user, event, post, social, storage, ranking, ws) with their outbox, worker and post-processor"]
        Argo --> TS["traffic-simulator"]
    end
```

## Layout of the `deploy` Repository

| Folder | Content |
| :--- | :--- |
| `apps/base/` | Base manifests of each component: `api-gateway`, `ms-user`, `ms-event`, `ms-post`, `ms-social`, `ms-storage`, `ms-ranking`, `ws-service`, `traffic-simulator`, `minio`, `clamd`, `mcp-meta-indexer`. A microservice groups its Deployments: API, outbox, worker and post-processor (`ws-service`: API, outbox and its dedicated Redis; `ms-storage` also has the `ms-storage-purge` CronJob). `apps/base/kustomization.yaml` does not list `mcp-meta-indexer`, and no ArgoCD application references it: its manifest is present but not applied by this tree. |
| `apps/overlays/prod/` | Production overlays (Kustomize): each service's PostgreSQL database for `ms-storage` and `ms-ranking` (`db-postgres/`), Sealed Secrets, ingress, `shared-infra` (shared Redis and secrets) and `storage-infra` for MinIO and ClamAV. |
| `infrastructure/` | Cluster foundation: `argocd`, `databases` (Redis, Neo4j and the PostgreSQL databases of `ms-user`, `ms-event`, `ms-post`, `ms-social` and `ws-service`; those of `ms-storage` and `ms-ranking` are in their `db-postgres/` overlay), `monitoring` (Datadog agent, dashboards, monitors), `namespaces`, `security` (cert-manager, Network Policies, Sealed Secrets, Traefik, resource quotas). |
| `submodules/` | Git submodules of the application repositories, pinned to the deployed commit (updated by CI through the `update-deploy` action of `ci-tools`). |

## Security and Zero-Trust Compliance

The K3s cluster follows the **PSA (Pod Security Admission) Restricted** standard.

### 1. Pod Security Standards (PSS)
Workloads apply the following constraints to prevent privilege escalation or compromise of the host node:
- **Non-root execution**: no container runs as `root` (user 0).
- **Read-only root filesystem**: the filesystem is read-only (only data folders or `/tmp` are mounted as `emptyDir`).
- **No privilege escalation**: forbidden by default.
- **Seccomp**: `RuntimeDefault` profile with all capabilities dropped (`drop: ["ALL"]`).

### 2. Sealed Secrets (asymmetric cryptography)
Rather than storing plain-text passwords in Git (or relying on hard-to-audit CI environment variables), Volontariapp uses **Bitnami Sealed Secrets**.
Secrets are encrypted locally with the cluster's public key (through `kubeseal`). Only the controller in Kubernetes holds the private key that can decrypt them into native `Secret` objects at deployment time.

### 3. Network Policies (default deny)
A default-deny policy blocks lateral traffic.
Even within the production namespace, `ms-user` cannot reach the `ms-social` database (`neo4j`). Egress and ingress flows are listed explicitly by label. Direct access from a microservice to the open Internet is blocked, except for identified required calls (for example Jev for `worker-ranking`).

### 4. TLS certificate management (Cert-Manager and Cloudflare)
- **Ingress controller**: Traefik handles TLS termination and host routing.
- **Automated certificates**: managed by **Cert-Manager** through the **DNS-01 challenge** with the **Cloudflare** API and Let's Encrypt.
- **DNS token protection**: the Cloudflare API token is stored in a SealedSecret (`cloudflare-api-token-secret`) and decrypted on the fly so that renewal is automatic.

---

## Resilience: Startup Ordering (InitContainers)

In a Kubernetes cluster, databases (PostgreSQL, Neo4j) and Redis often take longer to start than the NestJS services.
To avoid restart loops (`CrashLoopBackOff`), the Deployments include an **InitContainer** (`busybox`).
This InitContainer checks the TCP port of the dependency (for example `nc -zv ms-user-db-postgresql 5432`, or `nc -zv redis-master 6379` for the runners) in a wait loop before the main application container starts.

This gives a clean startup and lets pods recover on their own after a partial loss of the persistence layer.

---

## Secure Injection and Tooling

### 1. Kustomize patches and startup wrappers
For third-party components whose official images expect credentials in a non-standard format (for example Neo4j, which requires `neo4j/<password>` in the `NEO4J_AUTH` variable), a Kustomize patch wraps the startup command: a small shell command builds the variable from the SealedSecret values before starting the main daemon (`apps/overlays/prod/ms-social/db-neo4j/neo4j-security-patch.yaml`).

### 2. Git-sync sidecar for `mcp-meta-indexer`
The `mcp-meta-indexer` manifest (`apps/base/mcp-meta-indexer/deployment.yaml`) runs the indexer without baking the application source code into its Docker image:
- A `git-sync` sidecar container (`registry.k8s.io/git-sync/git-sync`) clones the [`deploy`](https://github.com/Volontariapp/deploy) repository and its submodules into a shared `emptyDir` volume (`/code`).
- The `mcp-meta-indexer` container reads this volume (working directory `/code/deploy`) to keep its index up to date.

As noted above, this manifest is not listed in `apps/base/kustomization.yaml`.
