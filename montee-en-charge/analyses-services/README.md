# CPU Analyses per Service

Detailed analyses, service by service, of what costs CPU on each request and how to reduce it. Written on 2026-11-09 by Claude Code agents in analysis-only mode (no code changed, no production database queried), from the code on `origin/main` and, when they exist, from the CPU profiles taken at 225 req/s ([chapter 04](../04-resultats.md), section 4.5). Each statement is labeled FAIT (fact), INFERENCE or NON VERIFIE (not verified). The reports are in French.

| Service | CPU profile | Report | Status |
| :--- | :--- | :--- | :--- |
| `ms-user` | none, estimates from reading the code | [ms-user.md](ms-user.md) | written |
| `ms-social` | summary of the profile at 225 req/s (file overwritten, see below) | [ms-social.md](ms-social.md) | written |
| `ms-event` | summary of the profile at 225 req/s (file overwritten), local micro-benchmarks | [ms-event.md](ms-event.md) | written |
| `ms-post` | none, estimates from reading the code and a local benchmark | [ms-post.md](ms-post.md) | written |
| `api-gateway` | summary of the profile at 225 req/s (file overwritten), detailed profile of 2026-11-08 | [api-gateway.md](api-gateway.md) | written |

## Note on the CPU profiles at 225 req/s

The three profiles taken at 10:03Z (gateway, `ms-social`, `ms-event`) were analyzed right after capture: 30.4 s each, 48 %, 70 % and 58 % busy. The figures in section 4.5 of [chapter 04](../04-resultats.md) come from that reading and remain valid (FAIT). The files were then **overwritten at 10:06:45Z** by a second capture started while the profiled pods were being deleted: they now only contain the process shutdown (`_kill`, shutdown hooks). The `ms-event` and `api-gateway` reports were written from these overwritten files, hence the warning at their top: they rely on the summary above, on the detailed gateway profile of 2026-11-08 and on reading the code. To get the inclusive time per handler, the profiles must be taken again, naming each file by its time so it is not overwritten.

## Key points for `ms-user`

- Only the `me` route calls it in the load mix (one `GetUser` per request).
- Each read runs two SQL queries instead of one (TypeORM, `findOne` with relations).
- ms-user weighs about 3 % of the node CPU: its optimizations yield 1 to 2 % of the node at most.
- **Security finding, not fixed (re-checked on 2026-12-02)**: `ListUsers` has no `GrpcInternalGuard` (`ms-user/src/modules/user/controllers/queries/user.query.controller.ts:75-91`) and returns the decrypted email. To be handled separately from performance (Lead Dev decision, 2026-11-09: review later).

## Key points for `ms-post`

- The `COUNT` of the total is the most expensive query of `ms-post-db`: a full scan of `posts` (5.6 ms in the benchmark, 50 times the page), because of the `"authorId" = :reader` term. The current total cache is keyed by reader: about 65 % hit rate in the ramp, close to 0 in real traffic.
- Each page runs two SQL queries (TypeORM "two queries" mode with `skip`/`take` and a join) and one `ms-social` call (`GetEventsRelatedToPosts`).
- The biggest platform lever: cache the post-to-event links in `ms-post`, which also relieves `ms-social`, the busiest process.
- Unexplained gap: about 9 ms of CPU per `listPosts` measured in production versus less than 1 ms explained by the database: a profile is the first action.
- The local benchmark scripts (schema, data, `EXPLAIN`) stayed in the agent's session directory and are not versioned.

## Key points for `ms-event`

- The search (`searchAdvanced`) passes each excluded identifier as a separate SQL parameter: up to 2,000 parameters and a query of nearly 14,000 characters, sent twice, because `getManyAndCount` adds a `COUNT(1)` without `LIMIT` with the same filter.
- INFERENCE: this `COUNT` over the whole `events` table, about 100 times per second, is the most likely cause of the load on `ms-event-db`, the busiest database.
- On the pod side, validating each identifier (`@IsUUID`) and serializing the 2,000 values weigh about 12 to 15 % (local micro-benchmarks).
- Main levers: remove or cache the `COUNT`, pass each list as a single array parameter, lighten identifier validation (security decision to make).

## Key points for `api-gateway`

- The RS256 internal token was signed on every request although it is valid for 1 hour: about 0.6 ms per request in the thread pool, invisible in the main thread profile, and on the critical path before the first gRPC call. (Since then, `@volontariapp/auth` can reuse a signed internal token for the same identity, see wave 2 in [chapter 08](../08-memoire-vague2-et-400.md).)
- The OpenTelemetry `express` and `router` instrumentations produce about 15 of the 20 spans per request; an environment variable in `deploy` is enough to turn them off.
- `events-list-app` chains 2 to 3 gRPC calls in series (exclusions, search, counters) that cannot be parallelized without breaking pagination: only the exclusions cache (C2) removes one round trip.
- Estimated total gain: 15 to 20 % of the gateway CPU (INFERENCE). Fastify and ES256 or EdDSA set aside for now.

## Key points for `ms-social`

- `GetSearchExclusions` accounts for about 70 % of the calls received by `ms-social` and 84 % of its Neo4j queries (INFERENCE, computed from the mix). Each call runs 2 Cypher queries, each in its own session, returning up to 1,001 rows.
- Correction of [chapter 04](../04-resultats.md), section 4.5: the most frequent log line is not the posts one. The exclusions lines contain the user identifier, which had scattered them in the count per message.
- The Neo4j driver (6.3.0) captures a stack trace for each result, with no option to avoid it: the only lever is to run fewer queries.
- Main levers: the exclusions cache at the gateway (C2, product decision, 20 to 60 % of `ms-social`), a single Cypher query for exclusions (`domain-social`, STOP rule), the per-read `info` lines moved to `debug`.
- A cache of verified tokens in `ms-social` alone would be useless: the gateway signed a new token on every request.

## Summary: what comes up in several reports

| Lever | Services involved | Where | Prerequisite |
| :--- | :--- | :--- | :--- |
| Exclusions cache (C2) | gateway, `ms-social`, Neo4j | `api-gateway` | Product decision on how long a block may take to apply |
| Reused internal token, cached verified tokens (C3) | gateway and all `ms-*` | `@volontariapp/auth` | STOP rule, security review |
| Per-call `info` lines moved to `debug` (plan 2.4) | all `ms-*`, gateway | each repository | none |
| Useless OpenTelemetry instrumentations turned off | all | `deploy` (`OTEL_NODE_DISABLED_INSTRUMENTATIONS`) | check a trace in Datadog afterwards |
| Two SQL queries instead of one (TypeORM, pagination or `findOne` with a join) | `ms-user`, `ms-post` | `domain-user`, `domain-post` | STOP rule |
| Expensive `COUNT` recomputed on each search or page | `ms-event`, `ms-post` | `domain-event`, `domain-post` | STOP rule, decision on the meaning of the total |
| New CPU profile, files named by time | all | Lead Dev | Do not delete the pod during capture |
