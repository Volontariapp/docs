# File Storage - Target Architecture

This folder describes the architecture chosen for storing files (images) in Volontariapp: post images, event photos, profile pictures and badge icons. The numbered design documents are in French.

> [!NOTE]
> **Status as of 2026-10-28: implemented for the main flows (avatar, post, event). Re-checked on 2026-12-02: the scan result publication and the periodic purge are now implemented too.** Documents 01 to 11 describe the target and the state of the code at the time of writing (RFC revised after an audit). For what actually exists, the code and the `volontariapp-file-storage-flow` skill are authoritative. The initial state of the code is kept in [01-etat-des-lieux.md](01-etat-des-lieux.md).

## Progress (checked in the code on 2026-10-28, last two rows re-checked on 2026-12-02)

| Item | Status | Where to check |
| :--- | :--- | :--- |
| gRPC contracts of the storage service | Done | `proto-registry`: `GenerateUploadUrl`, `ConfirmUpload`, `ConfirmFileAttachment`, `DeleteFile`, `GetFileMetadata`, `VerifyFilesExist` (deprecated) |
| `ms-storage` | Done | Command and query controllers in `ms-storage/src/modules/storage/controllers/` |
| Domain and pipeline | Done | `npm-packages`: `domain-storage`, `storage-pipeline` (S3, signed POST, magic bytes, clamd, re-encoding), `storage-client` |
| Asynchronous scan | Done | `worker-storage`: handler `scan-file.handler.ts` (job `storage.scan_file`) |
| Attachment and release | Done | `post-processor-storage`: creation, cover or avatar replacement, entity deletion, `user.deleted` |
| API Gateway | Done | `POST /storage/upload-url`, `POST /storage/files/:id/confirm`, `GET /storage/files/:id`; `fileIds` relayed by the post, event and user routes |
| Infrastructure | Done | `deploy`: MinIO and ClamAV (`storage-infra`), `ms-storage` PostgreSQL database; `ci-tools`: `minio`, `minio-init`, `clamd` locally |
| Mobile client | Partly done | `nativapp/src/api/storage/` and `use-post-images.ts` |
| Publishing the scan result to consumers | Done | Fixed in `domain-storage` 0.14.20: `storage.file_scanned`, `storage.file_rejected` and `storage.attachment_rejected` now name their streams (`FILE_SCANNED_TARGET_SERVICES`, `FILE_REJECTED_TARGET_SERVICES`, `ATTACHMENT_REJECTED_TARGET_SERVICES`); previously the empty `FILE_SCAN_RESULT_TARGET_SERVICES` made the outbox pusher skip them. `ms-storage`, `worker-storage` and `post-processor-storage` depend on `^0.14.20` |
| Cleanup and orphan purge | Done | `worker-storage`: handler `cleanup-files.handler.ts` (job `storage.cleanup_files`); `deploy`: CronJob `ms-storage-purge` (`apps/base/ms-storage/cronjob-purge.yaml`, every 15 minutes) that writes the job into `jobs_outbox` |

The failure scenarios ([11](11-scenarios-de-panne.md)) and the details of the waves ([10](10-plan-implementation.md)) were not re-checked line by line.

## In one sentence

The client uploads **directly** to S3 (MinIO locally) through a signed URL, into a **private quarantine**. `ms-storage` is the **sole owner** of files (metadata, scan, lifecycle). Business services (`ms-post`, `ms-event`, `ms-user`) only handle **`file_id` values**, never bytes or stored URLs.

## Navigation

Recommended reading order:

| # | Document | Content |
| :--- | :--- | :--- |
| 01 | [Current state](01-etat-des-lieux.md) | What exists in the code, what is missing, what is broken. |
| 02 | [Target architecture](02-architecture-cible.md) | Components, responsibilities, buckets, object keys, SYNC / ASYNC modes, pipeline. |
| 03 | [File lifecycle](03-cycle-de-vie-fichier.md) | `FileStatus`, `ScanStatus`, reservation, confirmation, result emission rule, concurrency. |
| 04 | [Post flow](04-flux-post.md) | Post images (ASYNC, the post waits for its media). |
| 05 | [Event flow](05-flux-event.md) | Event photo (ASYNC, the event stays visible). |
| 06 | [Avatar and badge flow](06-flux-avatar.md) | Profile picture and badge icon (SYNC). |
| 07 | [Cleanup and orphans](07-nettoyage-et-orphelins.md) | Releasing files, account deletion, purge, S3 lifecycle. |
| 08 | [Contracts and changes](08-contrats-et-evolutions.md) | Protobuf, `messaging`, `shared`, `domain-*`, SQL schema, configuration. |
| 09 | [Security](09-securite.md) | Threats, ownership, error mapping, traceability. |
| 10 | [Implementation plan](10-plan-implementation.md) | Work waves, compliance with the STOP rule. |
| 11 | [Failure scenarios](11-scenarios-de-panne.md) | Behavior when a component is unavailable, known limits. |

## Overview

```mermaid
flowchart LR
    F[nativapp] -->|HTTPS| GW[api-gateway]
    F -->|"Signed POST"| S3Q[("Private S3: quarantine/")]
    GW -->|gRPC| ST[ms-storage]
    GW -->|gRPC| MS["ms-post / ms-event / ms-user"]
    MS -->|"gRPC ConfirmFileAttachment"| ST
    ST --> DB[("PostgreSQL ms_storage.files")]
    ST -->|jobs_outbox| OB[outbox-storage]
    OB -->|BullMQ| W[worker-storage]
    W -->|"scan + re-encoding"| S3Q
    W -->|"clean version"| S3P[("Public S3")]
    W --> DB
    MS -->|"event_queue: created, replaced, deleted"| RS{{Redis Streams}}
    RS --> PPS[post-processor-storage]
    PPS --> DB
    OB -->|"storage.file_scanned / rejected"| RS
    RS --> PPM["pp-post / pp-event"]
    RS --> WS[ws-service]
    F -->|GET| S3P
```

## Decisions made

1. **Direct S3 upload through a signed POST** (`content-length-range` policy), signed with an endpoint reachable from the phone. The bytes never go through `api-gateway` or the microservices.
2. **A single upload path. SYNC processing by default, ASYNC if the file is large** (above the SYNC threshold of its `EntityType`) **or if synchronous processing fails technically**. The mode is decided by `domain-storage` from the `EntityType` and the declared size, never by the client. Avatars and badges always stay SYNC.
3. **Mandatory quarantine**: every upload lands in the private bucket. Only a scanned and re-encoded version is copied to the public bucket, which only allows anonymous `GetObject`.
4. **Business services store `file_id` values**, never URLs. The public URL is deterministic and computed at read time.
5. **Synchronous attachment by default, asynchronous if `ms-storage` is unavailable.** `ConfirmFileAttachment` reserves the files (ownership, type and state checked, idempotent, 2 s deadline). If `ms-storage` does not answer, the post or event is created anyway and `post-processor-storage` validates then attaches the files from the creation event. The final attachment (`ATTACHED`) always follows from that event, emitted in the same transaction as the entity write.
6. **Entity ids are computed before the write** from an idempotency key provided by the client. They survive fallbacks and retries.
7. **The scan result is only broadcast for an `ATTACHED` file**, by whichever of the two transitions (end of scan, attachment confirmation) arrives second. The business entity therefore always exists when its post-processor receives the result.
8. **Attachment transitions are commutative**: the arrival order of events across streams does not affect the final state.
9. **`post-processor-storage` is the single point of attachment and release** (creation, replacement, deletion, saga failure, account deletion).
10. **The `files` model and repository live in `@volontariapp/domain-storage`**, as for the other domains. The processing pipeline (S3, clamd, re-encoding) lives in a separate infrastructure package.
11. **`avatar_file_id` replaces `logo_path`**, **`icon_file_id` replaces `icon_path`**. The old fields are deprecated.
12. **SVG is refused** for badge icons. Administrators provide a PNG.

## Open decisions

| Topic | Proposal | Impact |
| :--- | :--- | :--- |
| SYNC mode size threshold | 1 MB for every type, to adjust after measuring the pipeline duration | `domain-storage`, `nativapp` |
| Event while its photo is being scanned | Visible with a placeholder | `ms-event`, `pp-event`, front end |
| Editing the media of an existing post | Not supported in the MVP | `ms-post` |
| Content of a deleted user | All their files are released, except badge icons | `pp-storage`, GDPR |
| Existing `logo_path` / `icon_path` data | Audit the content before migrating | `domain-user` |
| Gateway rate limiting | Prerequisite workstream, does not exist today | `api-gateway` |

The periodic purge trigger, previously listed here, is decided and implemented (Kubernetes `CronJob` that writes a job into `jobs_outbox`, see the progress table).

## Known issues, postponed after the MVP

The last review found 7 significant issues (P1 to P7) and a few minor points, all related to failures, rare races or the purge. They do not block the success paths and are detailed, with their planned fix, in [11-scenarios-de-panne.md](11-scenarios-de-panne.md), section 3. Two of them go beyond storage and concern the whole platform: losing events in the DLQ (P2) and the `job:outbox:failure` bug (P4, still present on 2026-12-02, see [C3](../architecture/C3-Async-Patterns-And-Flows.md)).
