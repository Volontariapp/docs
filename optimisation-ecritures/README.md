# Write Optimization

Folder written on 2026-11-10 by a Claude Code agent, from a first analysis of the writes (code reading by another model) that this folder checks, corrects and completes. It answers one question: **what must change so that a write (creating a post, liking, participating, creating or editing an event) costs fewer round trips, and so that no event gets lost along the way?** The chapters are in French.

The code read is `origin/main` on 2026-11-10 (`npm-packages` add719b8, `outbox-runners` 2028223, `post-processors-runner` 19e0d892, `workers-runners` 37dc441, `ms-*`, `deploy` e010ccc). TypeORM is read from the `typeorm@0.3.31` tarball, the version resolved by every `yarn.lock`. The measurements come from the production databases, read-only.

**Status as of 2026-11-10 around 16:00: L0, L2 and L3 in production, L4 published, phase 1 of L9 in production.** L4 is being wired into the runners (outbox-runners#49); worker-social (workers-runners#65) under review; the `async` phase of L9 waits for the [ticket in chapter 12 of `montee-en-charge`](../montee-en-charge/12-ticket-l9-prerequis-async.md); L5 to L8 and L10 to L12 remain to do. The batch-by-batch tracking is in chapter 03, section "Avancement" (progress).

## Summary

1. **The shared foundation costs more than the domains.** `BaseRepository.update()` makes 6 SQL round trips to change one column (COUNT, SELECT, BEGIN, UPDATE, COMMIT, re-read with relations), and `create()` re-reads the row by its id before inserting it whenever the id is set in code, which is the case for every `event_queue` row.
2. **The outbox runs 6 SQL queries and 1 Redis round trip per row**, that is 303 SQL queries and 50 Redis round trips for a batch of 50, versus 4 SQL and 1 Redis possible.
3. **Measured in production: 147 events stuck since 2026-11-07 15:37** (107 in `PROCESSING`, 40 in `FAILED`) across five databases. No code picks them up again. This is the most important finding of the folder: today the outbox delivers "at most once", not "at least once".
4. **The outbox delay is measured** on `ms-ranking`: p50 0.44 s, p95 1.63 s, p99 3.11 s between the write and the switch to `COMPLETED` (142 rows, 24 h).
5. **`pg_stat_statements` can be installed but is not loaded** in the seven databases (`shared_preload_libraries` empty). Without it, no gain can be quantified in production.
6. **The post-processors run one Redis `SET NX` per message**, on the Redis message id rather than the event id, and a lock set by a pod that dies makes the message be skipped when it is reclaimed.
7. **ms-social writes to Neo4j then to PostgreSQL with no link between the two**, and swallows the outbox error as a `warn`: a like can exist without `post.liked`.
8. **A read writes**: each read of a stale `ms-ranking` list opens a transaction and upserts `ranking_request` (5.3 million updates measured for 67,000 rows).
9. **The BullMQ workers process one job at a time** (default of `bullmq` 5.81.5), except `worker-ranking` (5).
10. **Proposed order**: measure, make the outbox safe (recovery and idempotency), then lighten the `database` foundation, then the domains.

## Chapters

| Chapter | Content |
| :--- | :--- |
| [01 - Verified findings](01-constats-verifies.md) | The 11 findings of the first analysis classified (confirmed, wrong, to be qualified), the new findings, round trips per operation before and after, the path of a write from the gateway to the post-processor |
| [02 - Measurement](02-mesure.md) | What was measured in production, how to enable `pg_stat_statements`, the counters to follow, the write routes the ramp must test |
| [03 - Implementation plan](03-plan-d-implementation.md) | Batches of 3 hours at most: repository, files, exact change, tests, STOP rule, risks, rollback, acceptance criterion |
| [04 - Consistency risks](04-risques-de-coherence.md) | Idempotency on the event id, Neo4j and outbox atomicity, outbox batches and failure window, SQL triggers |
| [05 - Not verified](05-non-verifie.md) | What remains to be looked at, and with which tool |
| [06 - L9 design](06-conception-l9-ms-social.md) | ms-social "PostgreSQL first": `social_edge` table, worker-social applying to Neo4j, event ordering, concurrency, rejected options |
| [07 - L11 options](07-options-l11-ms-ranking.md) | The write-on-read in ms-ranking: how it works, options, recommendation, expected decision |

## Implementation order

| Order | Batch | Repository | Why in this position |
| :--- | :--- | :--- | :--- |
| 1 | L0 Measurement: `pg_stat_statements` | `deploy` + an action by the Lead Dev | Without counters, no batch can prove its gain |
| 2 | L1 Write ramp | `traffic-simulator` (requirement only) | Provides the load that makes the counters readable |
| 3 | L2 Faster outbox wake-up | `deploy` | One variable, immediate latency gain, trivial rollback |
| 4 | L3 Idempotency on the event id | `npm-packages` (`post-processors`) | Prerequisite of any outbox recovery: without it, recovering creates duplicates |
| 5 | L4 Recovery of stuck rows | `npm-packages` (`database`) | Makes the outbox "at least once"; unblocks the 147 rows after a decision |
| 6 | L5 Batched outbox | `npm-packages` (`database`) | 303 SQL down to 4 per batch; depends on L3 and L4 |
| 7 | L6 `update()` and `create()` of the foundation | `npm-packages` (`database`) | Affects every write at once |
| 8 | L7 Post and event creation | `npm-packages` (`domain-post`, `domain-event`) | Useless re-reads after insert |
| 9 | L8 Saga and job success in batches | `post-processors-runner`, `npm-packages` (`post-processors`) | One query per batch instead of one `update()` per event |
| 10 | L9 ms-social: PostgreSQL first, Neo4j through a worker (chapter 06) | `npm-packages` (`messaging`, `domain-social`), `ms-social`, `workers-runners`, `deploy` | Consistency first, and smoothing of the writes to Neo4j |
| 11 | L10 Connection pool | `npm-packages` (`bridge`, `config`) then `ms-*` | Actual pool size, connection budget |
| 12 | L11 Write-on-read in ms-ranking | `ms-ranking`, `npm-packages` (`domain-ranking`) | Business decision first |
| 13 | L12 Badge counters and worker concurrency | `post-processors-runner`, `workers-runners`, `deploy` | Local gains, to do when measurements justify it |

Each batch that touches `npm-packages` follows the STOP rule (`AGENTS.md`, section 1): one PR, publication by CI, and only then `yarn up` in the consumers, in another PR.

## Glossary

| Term | Meaning in this folder |
| :--- | :--- |
| **Round trip (RT)** | A request sent and its response awaited before the next one. `BEGIN` and `COMMIT` are each one |
| **Outbox** | The `event_queue` (events to Redis Streams) and `jobs_outbox` (jobs to BullMQ) tables written in the business transaction, then pushed by a runner |
| **Claim** | The `UPDATE ... SET status = 'PROCESSING' ... FOR UPDATE SKIP LOCKED RETURNING *` that reserves a batch of outbox rows |
| **Recovery (reaper)** | Code that puts back to `PENDING` a row left too long in `PROCESSING`, or retries a `FAILED` row |
| **At most once / at least once** | Delivery guarantee: a message can be lost but never duplicated, or never lost but sometimes duplicated (it must then be deduplicated) |
| **FAIT, INFERENCE, NON VERIFIE** | Labels used in the French chapters. FAIT (fact) is a cited line of code or a command output read on 2026-11-10. INFERENCE is unmeasured reasoning. NON VERIFIE (not verified) was not looked at |
