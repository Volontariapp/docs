# 05 - PR Plan & Work Batches

> Condensed translation. The full original is in French: [05-plan-de-pr-et-lots.fr.md](05-plan-de-pr-et-lots.fr.md).

Objective: clean Pull Request ordering, minimal PRs in `npm-packages`, and precise batches suited for parallelization by subagents. A single batch fits within 3 hours maximum; a PR may group related sub-batches.

## 1. Universal Rules

1. **Immediate STOP Rule** (`AGENTS.md` Section 1): after editing `proto-registry` or `npm-packages`: compile, test, create changeset, halt, open PR, await CI package publication, and only then update downstream consumers. Zero `any` or fake type castings.
2. **Session-Level Lock Isolation**: lock state is session-scoped (`$STATE_DIR/$SESSION`). Subagents inherit the parent session ID. Once a file in `proto-registry` or `npm-packages` is touched, downstream edits are rejected. **Implication (D21):** orchestrators delegate upstream contract edits to isolated subshells (`claude -p`).
3. **Releasing the Lock**: executed following CI publication (`! .claude/hooks/stop-rule-guard.sh release`) once all three release criteria in `AGENTS.md` Section 1 are verified via `npm view`.
4. **Git Worktree Isolation**: one worktree per work batch under `.worktrees/<name>/`.
5. **Test-First (TDD)**: mocks and factories placed in separate files.
6. **No Local E2E**: push branch and rely on GitHub Actions `e2e` matrix jobs.
7. **Skill Evolution Loop**: before closing a batch, run `python3 .agents/skills/volontariapp-skill-evolution/scripts/evolve.py plan` and review impacted skills.
8. **Discord Notifications**: single webhook post per PR once green and conflict-free (`AGENTS.md` Section 7).
9. **No Root Grepping**: query `mesh-mcp` tools (`smart_search`, `find_dependents`, `analyze_impact`, `analyze_grpc`).

## 2. Dependency Waves

```mermaid
flowchart TD
  LE01[LE-01 proto-registry: end_at_from] --> NA[npm-packages A, Automated: contracts]
  NA --> LE05[LE-05 npm-packages B: contracts, domain-event, messaging]
  LE05 --> LE06[LE-06 ms-event]
  LE05 --> LE07[LE-07 api-gateway: endAtFrom]
  LE05 --> LE08[LE-08a & 08b ws-service]
  LE05 --> LE09[LE-09 api-gateway: sharing]
  LE02[LE-02 nativapp: baseline] --> LE03[LE-03a & 03b nativapp: screen]
  LE04[LE-04 api-gateway: demo seed] -.-> LE03
  LE03 --> LE10[LE-10 nativapp: endAtFrom]
  LE06 --> LE10
  LE07 --> LE10
  LE03 --> LE11[LE-11a & 11b nativapp: location sharing]
  LE08 --> LE11
  LE09 --> LE11
  LE10 --> LE13[LE-13 docs & skills]
  LE11 --> LE13
```

| Wave | Batches | Execution Sessions | Notes |
| :--- | :--- | :--- | :--- |
| Wave 0 | Orchestrator: LE-02 then LE-03a/b; LE-04. Isolated processes: LE-01, LE-05 | 1 orchestrator session, 2 isolated shells | LE-01 awaits merge (Gate 1). **Demo P1+P2 available after LE-02, LE-03a/b, and LE-04** |
| Wave 1 | Automated PR `npm-packages` A; merge, rebase LE-05, run `changeset version`, PR B | LE-05 runner | PR A first, then PR B rebased onto A |
| Wave 2 (Post-Unlock) | LE-06, LE-07, LE-08a, LE-08b, LE-09 concurrently | 5 worktrees | LE-07 and LE-09 touch same repo: 2 branches, 2 PRs. LE-08a/b: stacked `ws-service` PR |
| Wave 3 | LE-10, LE-11a, LE-11b | 3 worktrees | LE-10 can merge ahead of deployment (param ignored); LE-11 requires deployed LE-08/LE-09 |
| Wave 4 | LE-13 | 1 session | Status documentation and skill evolution |

## 3. Pull Request Sequencing

| # | PR | Repository | Batch | Dependencies | Human Gate |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `proto-registry`: `end_at_from` | `proto-registry` | LE-01 | None | G1: Merge, triggers automated npm PR |
| 2 | Routing and Selection Baseline | `nativapp` | LE-02 | None | None |
| 3 | Ongoing Events Demo Seed | `api-gateway` | LE-04 | None | None |
| 4 | "Live Event" Screen (stacked on PR 2) | `nativapp` | LE-03a, LE-03b | PR 2 | Visual validation on simulator |
| 5 | **`npm-packages` A**: contracts regen (automated) | `npm-packages` | None | PR 1 merged | G2a: CI package release |
| 6 | **`npm-packages` B**: contracts, domain-event, messaging | `npm-packages` | LE-05 | PR 5 merged | G2b: CI release, lock release |
| 7 | `endAtFrom` Query Filtering | `ms-event` | LE-06 | PR 6 published | None |
| 8 | `endAtFrom` Gateway DTO | `api-gateway` | LE-07 | PR 6 published | None |
| 9 | Internal Endpoint & `live.position` Handler | `ws-service` | LE-08a, LE-08b | PR 6 published | Security review prior to merge |
| 10 | Sharing Authorization Endpoints | `api-gateway` | LE-09 | PR 6 published | Security review prior to merge |
| 11 | Ingest `endAtFrom` on Mobile | `nativapp` | LE-10 | PR 4 & PR 6 published | None |
| 12 | Participant Sharing & Organizer Map | `nativapp` | LE-11a, LE-11b | PR 4, 9, 10 deployed | Security review prior to merge |
| 13 | (Optional) Capacity Check on RSVP | `api-gateway` | LE-12 | Decision Q3 | None |
| 14 | Documentation & Skills Evolution | `docs`, `meta` | LE-13 | PR 11, 12 | None |

## 4. Work Batches Detail

### LE-01: Proto Field `end_at_from`
- **Status**: Delivered (2026-11-07), `proto-registry` PR #41 merged.
- **Repository**: `proto-registry`. **Skill**: `volontariapp-proto-contract-evolution`.
- **Done When**: `buf lint` and `buf breaking --against '.git#branch=main'` pass cleanly; PR pushed, immediate stop.

### LE-02: Selection & Routing Baseline
- **Status**: Delivered (2026-11-07), `nativapp` PR #111 merged.
- **Repository**: `nativapp`. **Skills**: mobile skills, `tdd`.
- **Done When**: Unit tests pass for selection rules, coordinate inversions, and OSRM fallbacks; zero UI rendering.

### LE-03a: Live Event Screen & State Hook
- **Status**: Delivered (2026-11-07), `nativapp` PR #112 merged.
- **Repository**: `nativapp`.
- **Done When**: Full acceptance criteria verified via render tests across all `LiveScreenStatus` states.

### LE-03b: Mobile Navigation & Entrypoint
- **Status**: Delivered (2026-11-07), `nativapp` PR #114 and #115 merged.
- **Repository**: `nativapp`.
- **Done When**: FAB button routes correctly; `use-has-live-participation` tests pass; verified visually on simulator.

### LE-04: Demo Live Events Seed
- **Status**: Delivered (2026-11-07), `api-gateway` PR #109 merged.
- **Repository**: `api-gateway`. **Skill**: `volontariapp-api-gateway`.
- **Done When**: Seeds active events with injected clocks covering standard, closing soon, and full profiles.

### LE-05: `npm-packages` Manual PR B
- **Status**: Delivered (2026-11-07), `npm-packages` PR #302 (automated) then #301 merged.
- **Repository**: `npm-packages`. **Skill**: `volontariapp-shared-npm-package-change`.
- **Done When**: `contracts`, `domain-event` query filter, and `messaging` live types compiled and verified.

### LE-06: `ms-event` Query Filtering
- **Status**: Delivered (2026-11-07), `ms-event` PR #91 merged.
- **Repository**: `ms-event`. **Skill**: `volontariapp-grpc-microservice`.
- **Done When**: gRPC handler filters events ending after `endAtFrom`.

### LE-07: `api-gateway`: `endAtFrom` DTO
- **Status**: Delivered (2026-11-07), `api-gateway` PR #110 merged.
- **Repository**: `api-gateway`. **Skill**: `volontariapp-api-gateway`.
- **Done When**: Exposes validated ISO 8601 query parameter in Swagger and forwards to gRPC client.

### LE-08a & LE-08b: `ws-service` Internal Endpoints & Handlers
- **Status**: Delivered (2026-11-07), `ws-service` PR #54 merged.
- **Repository**: `ws-service`.
- **Done When**: `/internal/live` routes guarded by token and user binding; `live.position` rate-limited and routed to organizer.

### LE-09: `api-gateway` Sharing Authorization
- **Status**: Delivered (2026-11-07), `api-gateway` PR #111 merged.
- **Repository**: `api-gateway`.
- **Done When**: Validates event state and attendance before calling `ws-service` internal grant endpoint.

### LE-10: `nativapp`: Server-Side `endAtFrom`
- **Status**: Delivered (2026-11-07), `nativapp` PR #116 merged.
- **Repository**: `nativapp`.
- **Done When**: Forwards `endAtFrom` in query params; retains client-side validation as safety guard.

### LE-11a: `nativapp` Participant Location Sharing
- **Status**: In progress.
- **Repository**: `nativapp`.
- **Done When**: Location toggle disabled by default; client arrival stops sharing; coordinate precision clamped.

### LE-11b: `nativapp` Organizer Participant Map
- **Status**: Pending.
- **Repository**: `nativapp`.
- **Done When**: Renders participant positions on organizer event map; automatically purges stale points after 120s.

### LE-13: Documentation & Skill Updates
- **Status**: Maintained throughout milestone.
- **Repository**: `docs`, `meta`.
- **Done When**: All markdown specifications reflect live status; `evolve.py` sync executed.

## 5. Human Decision Gates

| Gate | Trigger | Responsible |
| :--- | :--- | :--- |
| G1 | Merge `proto-registry` PR | Lead Dev |
| G2a, G2b | Automated and Manual `npm-packages` releases | CI and Lead Dev |
| Deployment | K3s ArgoCD rollout of backend services | Lead Dev |
| Security | Review of sharing authorization PRs | Lead Dev |
| Visual | Visual verification on Expo simulator | Lead Dev |

## 6. Definition of Done

- Unit tests passing with clean lint and type checks.
- Zero PII (latitude/longitude) in log outputs.
- `evolve.py plan` executed and documented.
- No `any` or fake type assertions.
