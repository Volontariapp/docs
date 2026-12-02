# Scaling Up: From 200 to 300 Requests per Second

Folder written on 2026-11-09 from the measurements of the evening of 2026-11-08 (the Lead Dev, with a Claude Code agent). It answers one question: **what must be done for the platform to sustain 300 requests per second on the current machine?** It explains what was measured, what that proves and does not prove, then the implementation plan, step by step. The chapters are in French.

**Status as of 2026-11-10: 400 req/s sustained on the 4-route mix, but a cold Neo4j breaks the first burst.** With the VM memory floor raised to 14 GB and wave 2 deployed, 300 req/s pass with 0 errors and a p95 of 166 ms, and 400 req/s with a p95 of 196 ms, with the node at 52 % CPU ([chapter 08](08-memoire-vague2-et-400.md)). After a Neo4j restart or hours without work, 100 req/s give 80 % errors: Neo4j runs with 1 CPU because of a configuration mistake and its reads have no timeout ([chapter 09](09-demarrage-a-froid.md), fixes in PR). These figures do not measure the real app, which reads `/ranking/feed` and `/ranking/events`: the ramp is being redesigned ([chapter 10](10-suites.md)).

History: on 2026-11-09 at 14:00, 300 req/s held once, at the limit on the second pass, and the following ramps collapsed for lack of memory ([chapters 06](06-resultats-vague1.md) and [07](07-ms-event-db-et-memoire.md)).

## Chapters

| Chapter | Content |
| :--- | :--- |
| [01 - Measurements and method](01-mesures-et-methode.md) | Machine, load ramp method, results step by step, what is already delivered, limits of the measurements |
| [02 - Analyses](02-analyses.md) | Where the CPU goes, the incidents explained, the gateway profile, logs, OpenTelemetry, gRPC load balancing, the hardware hypothesis, the Go question |
| [03 - Implementation plan](03-plan-d-implementation.md) | CPU budget, phases with decision gates, files to modify, success criteria, risks, open decisions |
| [04 - Results](04-resultats.md) | What was delivered (PRs), ramps before and after, gRPC load balancing, CPU profiles at 225 req/s, host frequency, what limits at 275 req/s |
| [Per-service analyses](analyses-services/README.md) | What costs CPU in each service and how to reduce it (the five services and a summary) |
| [05 - Plan to 300](05-plan-vers-300.md) | Phases A (host), B (Node memory), C (code), D (final measurement), decision gates, open decisions |
| [06 - Wave 1 results](06-resultats-vague1.md) | Seven changes (OpenTelemetry, logs, HTTP, caches, validation, deadlines), ramp from 225 to 300 req/s, CPU per pod, cache hit rate, next bottleneck |
| [07 - ms-event-db, then VM memory](07-ms-event-db-et-memoire.md) | Confirmation at 300 req/s, EXPLAIN of the search total, `domain-event` 3.17.0, two collapses caused by lack of memory, next steps |
| [08 - VM memory, wave 2, then 400 req/s](08-memoire-vague2-et-400.md) | Proxmox balloon, Traefik limits, wave 2 (tokens, exclusions, post pages, GetUser), ramps up to 400 req/s, headroom per component, limit of the 4-route mix |
| [09 - Cold start](09-demarrage-a-froid.md) | First burst failure, two tests that separate the hypotheses, Neo4j at 1 CPU by mistake, fixes C1 to C5, acceptance criterion |
| [10 - Follow-ups](10-suites.md) | Realistic ramp (decisions, batches L1 to L8), post-processor shutdown (SIGTERM), write optimization, implementation order, working rules |
| [11 - Handover](11-passation.md) | State of each workstream on 2026-11-10, open PRs, commands, decisions and pitfalls for the next agents |
| [12 - Ticket: prerequisites of async L9](12-ticket-l9-prerequis-async.md) | Cleaning up `social_edge` in deletions done by the post-processors, no more swallowed outbox errors in `domain-social` (STOP) |
| [13 - Remaining workstreams](13-chantiers-restants.md) | **Read first to resume the work**: state on the evening of 2026-11-10, then, workstream by workstream, steps, files, commands and acceptance criteria (E2E, ramp to 300, async L9, L5, L11, L6 to L8, L10, L12, skills, debts) |

## Summary (as of 2026-11-09)

1. **Today**: 200 req/s hold without errors but without headroom (p95 1.3 s). 250 req/s collapses. The practical ceiling is around 200.
2. **For 300 req/s on 14 vCPU**, CPU per req/s must go from 52m to about 36m: **31 % less per request**, or 3.2 vCPU to save at equal throughput.
3. **It is not a language problem.** The gateway CPU profile shows gRPC at 6 % of its time, garbage collection at 16 %, logs at about 15 % and OpenTelemetry at about 13 %. A rewrite in Go is not justified by this profile.
4. **The gains are in configuration and a few code fixes**: log level (ignored today), OpenTelemetry sampling (100 % today), a bounded cache of reads identical for everyone, spreading gRPC connections across replicas.
5. **The estimated sum of these gains is 2.0 to 3.5 vCPU for the 3.2 needed**: reaching 300 req/s is plausible but not guaranteed.
6. **Three uncertainties to clear first**: the 150 req/s steps replayed tonight degraded three times without an established cause (cold gateway pods? host CPU power limit? something else?), the real share of logs outside the gateway, and the hardware ceiling of the host.
7. **Proposed order**: measurements (half a day), configuration (one day), code (two to four days), gRPC load balancing (two to three days), final measurement. Each phase has a gate: move to the next one only if the cost per request has dropped.
8. **If 300 is not reached after the four phases**, the options are, in order: a targeted Go port of the four hot routes, the host power limit, a second machine.

## Glossary

| Term | Meaning in this folder |
| :--- | :--- |
| **req/s** | HTTP requests per second received by the public gateway |
| **p50, p95, p99** | Time under which 50 %, 95 % and 99 % of requests respond. The p95 is our indicator: it tells what 1 user in 20 experiences |
| **vCPU** | A virtual core of the VM. The VM has 14 of the 16 threads of the physical machine |
| **mCPU, "m"** | Thousandth of a vCPU: 500m = half a vCPU |
| **HPA** | HorizontalPodAutoscaler: adds or removes gateway pods based on its load |
| **Cold pod** | A pod that has just started: its JavaScript code is not optimized yet and its connections are not open |
| **OOMKilled** | Pod killed by Kubernetes because it exceeds its memory limit |
| **GC** | Garbage collector: Node's work to free memory. The more objects a program creates (log lines, spans), the more it costs |
| **Span** | OpenTelemetry trace unit (one measured operation, sent to Datadog) |
| **PSI** | Linux kernel pressure stall information: measures the time tasks wait for CPU or disk |
| **Marginal** | Cost of the next request: CPU added by each additional req/s |
| **FAIT, INFERENCE, NON VERIFIE** | Labels used in the French chapters. FAIT (fact) is read from a tool output or a cited line of code. INFERENCE is unmeasured reasoning. NON VERIFIE (not verified) was not looked at |
