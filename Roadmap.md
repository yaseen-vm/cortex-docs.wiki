# Roadmap

This document outlines the phased implementation plan for the Cortex platform, from infrastructure setup through predictive intelligence. Each phase has clear acceptance gates before the next begins.

---

## Phase Overview

| Phase | Name | Status |
|-------|------|--------|
| Phase 0 | Design & Specification | ✅ Complete |
| Phase 1 | Foundation & Infrastructure | 🔜 Next |
| Phase 2 | Analysis Pipeline MVP | ⬜ Planned |
| Phase 3 | Fix Tournament & Fast Learning | ⬜ Planned |
| Phase 4 | Dashboard, Reporting & Integrations | ⬜ Planned |
| Phase 5 | Enterprise & V1 | ⬜ Planned |
| Phase 6 | Predictive Intelligence (V2) | ⬜ Planned |

---

## Phase 0 — Design & Specification ✅

**Goal:** Complete requirements, API contracts, design system, and architectural decisions before writing any implementation code.

**Deliverables completed:**
- `Requirements.md` — Full functional (FR-xxx), non-functional, and business requirements
- `API-Contracts.md` — Canonical TypeScript interfaces + full REST API endpoint definitions
- `API-Reference.md` — Public-facing API documentation
- `Frontend-Routes.md` — Next.js App Router route definitions
- `Wireframes-And-Design.md` — "Neural Precision" design system + wireframes for all 11 screens
- `Tech-Stack.md` — Definitive library and framework choices with justifications
- `Gap-Analysis.md` — Tracked and resolved all discrepancies between requirements, API contracts, and UI
- `Architecture.md` — Full system architecture including two-service design (cortex-service + cortex-agent-runner)
- `Agent-Design.md` — Complete agent taxonomy, LangGraph graphs, CrewAI crews, AutoGen patterns

---

## Phase 1 — Foundation & Infrastructure 🔜

**Goal:** Scaffold both services, connect all data stores, wire the GitHub App, and establish the BullMQ job pipeline. No AI agents in this phase — focus on reliable plumbing.

### cortex-service (NestJS)
- [ ] Project scaffold with NestJS CLI, TypeScript strict mode, ESLint + Prettier + Husky
- [ ] Prisma schema: all data models from `API-Contracts.md` + initial migration
- [ ] PostgreSQL connection + health check endpoint
- [ ] BullMQ setup (Redis connection, queue definitions, job producers)
- [ ] GitHub App registration and webhook receiver (signature validation)
- [ ] `AnalysisRun` lifecycle: QUEUED → IN_PROGRESS → COMPLETED / FAILED
- [ ] Auth.js setup (GitHub OAuth, NextAuth session management)
- [ ] All REST API routes scaffolded (return 501 Not Implemented stubs)
- [ ] OpenTelemetry + Winston structured logging baseline

### cortex-web (Next.js)
- [ ] Project scaffold with Next.js App Router, Tailwind CSS, Shadcn UI
- [ ] Auth.js session provider wired
- [ ] TanStack Query client configured with all API route hooks (typed against API-Contracts.md)
- [ ] Neural Precision design tokens (colors, fonts, spacing) configured in Tailwind

### cortex-agent-runner (Python)
- [ ] Python project scaffold: Poetry, black, ruff, mypy strict
- [ ] LangChain + LangGraph + CrewAI + AutoGen installed and version-pinned
- [ ] BullMQ consumer (via `bullmq` Python port or `arq` + Redis adapter)
- [ ] PostgreSQL connection (SQLAlchemy + asyncpg)
- [ ] Qdrant client connection + health check
- [ ] Neo4j connection (neo4j Python driver) + health check
- [ ] `CortexAuditCallback` (LangChain BaseCallbackHandler) — logs all LLM calls to `AgentDecision` table
- [ ] LangGraph Redis checkpointer configured

### Infrastructure
- [ ] Docker Compose for local dev (cortex-service, cortex-web, cortex-agent-runner, PostgreSQL, Redis, Neo4j, Qdrant)
- [ ] Environment variable schema documented and validated on startup
- [ ] Basic Kubernetes Helm chart skeleton (values.yaml, deployment templates)

**Phase 1 Gate:** All services start, connect to their data stores, and exchange a test BullMQ job successfully. GitHub App webhook is received and creates an `AnalysisRun` record.

---

## Phase 2 — Analysis Pipeline MVP

**Goal:** Full analysis pipeline working end-to-end. A PR merge on a connected repo triggers analysis, runs all 5 agents, and creates GitHub Issues with RCA and causal chains.

### Ingestion & Indexing
- [ ] Git clone + incremental diff ingestion (FR-101, FR-102, FR-103)
- [ ] Tree-sitter AST parsing for Python, TypeScript, JavaScript, Go, Java, Ruby (FR-104)
- [ ] Qdrant Semantic Index — initial population + incremental update (FR-105)
- [ ] Neo4j CMG schema — module nodes, dependency edges, health scores, change frequency (FR-106)
- [ ] ADR / README architectural intent ingestion (FR-107)
- [ ] CVE feed subscription (NVD, OSV) for Sentinel (FR-108)

### Analysis Agents (LangGraph + CrewAI + LangChain)
- [ ] `ContextAssembler` LangChain chain (Qdrant retrieval + Neo4j CMG traversal + compression)
- [ ] `AnalysisPipelineGraph` (LangGraph): fan-out to 5 agents, fan-in to synthesizer
- [ ] Historian agent (CrewAI) — temporal drift detection
- [ ] Archaeologist agent (CrewAI) — root cause tracing
- [ ] Architect agent (CrewAI) — structural violation detection
- [ ] Sentinel agent (CrewAI) — security & dependency risk
- [ ] Profiler agent (CrewAI) — performance regression detection
- [ ] Issue Synthesizer: standard mode (semantic dedup + 5-dimension scoring) (FR-202, FR-203)
- [ ] GitHub Issue creation with all structured fields (FR-204, FR-205)
- [ ] False positive feedback endpoint wired to learning loop (FR-206)
- [ ] LangGraph checkpoint state in Redis (crash recovery)

### Dashboard (MVP)
- [ ] `/dashboard` — aggregate health score + active issue counts
- [ ] `/repos/[owner]/[repo]/issues` — filterable issue list
- [ ] `/repos/[owner]/[repo]/issues/[id]` — RCA + causal chain + confidence score

**Phase 2 Gate (MVP Acceptance Criteria):**
- GitHub App installs and Cortex triggers analysis within 5 min of a PR merge
- At least 5 issue categories detected with < 15% false positive rate on 3 pilot repos
- GitHub Issues created with all required structured fields (FR-204)
- CMG queryable via internal API
- Dashboard displays health score and issue list

---

## Phase 3 — Fix Tournament & Fast Learning

**Goal:** Complete fix generation, validation, PR creation, and the fast learning cycle. Reviewer DNA model built. AutoGen refinement loop operational.

### Fix Tournament (LangGraph + CrewAI)
- [ ] `FixTournamentGraph` (LangGraph): parallel fix agents + sequential validation sub-graph + meta-judge
- [ ] ConservativeFixer, RefactorFixer, DefensiveFixer (CrewAI) — Strategies A/B/C
- [ ] PerformanceFixer, SecurityFixer (CrewAI) — Strategies D/E (optional, per config)
- [ ] Sandboxed container execution for validation (SC-03)
- [ ] Full validation sub-graph: syntax → tests → lint → blast radius → regression → secret scan (FR-303)
- [ ] Meta-Judge selection (LangChain weighted scoring) (FR-304)
- [ ] Reviewer Simulator (LangChain, built from DNA profile) (FR-305)
- [ ] GitHub PR creation with full metadata: confidence scores, causal chain, test results, reviewer simulator output (FR-401, FR-402)
- [ ] PR labeling and reviewer assignment from CODEOWNERS (FR-403, FR-406)
- [ ] PR size limits enforced (FR-404)
- [ ] Human-in-the-loop interrupt via LangGraph `interrupt()` (BR-03)
- [ ] Merge conflict auto-rebase (FR-408)

### Fix Refinement (AutoGen)
- [ ] `FixRefinementLoop` AutoGen GroupChat (FixAgent + ReviewerSimulatorAgent + CodeValidatorAgent + OrchestratorProxy)
- [ ] Rejection handling: capture review comments, classify reason, feed into refinement loop (FR-407)
- [ ] Human escalation after 3 failed rounds: label + notify (AR-06)

### Learning Loop — Fast Cycle
- [ ] `FastLearningGraph` (LangGraph): Reviewer DNA update + confidence weight adjustment (FR-501)
- [ ] Reviewer DNA cold-start from CODEOWNERS + 90-day PR history (FR-505)
- [ ] Fix strategy success rate tracking per issue category

### Dashboard — PR Pipeline
- [ ] `/repos/[owner]/[repo]/pull-requests` — Cortex PR history + status
- [ ] `/repos/[owner]/[repo]/pull-requests/[id]` — meta-judge rationale + reviewer simulator output

**Phase 3 Gate (V1 partial):**
- Fix Tournament generates and validates candidates for at least 8 issue categories
- Cortex PR merge rate > 60% on pilot repos
- Reviewer DNA model demonstrably improves merge rate vs. baseline

---

## Phase 4 — Dashboard, Reporting & Integrations

**Goal:** Full KPI dashboard, all reporting views, Slack integration, GitHub Checks, and medium + slow learning cycles.

### Dashboard
- [ ] `/repos/[owner]/[repo]/health` — MTTD, MTTF, defect escape rate (FR-602)
- [ ] `/repos/[owner]/[repo]/tech-debt` — amortization schedule, ROI analysis (FR-603)
- [ ] `/repos/[owner]/[repo]/architecture` — structural drift + intent violation history (FR-605)
- [ ] `/repos/[owner]/[repo]/settings` — autonomy level, branch targets, agent config
- [ ] `/settings` — org settings, integrations, members, audit log, billing

### Reporting
- [ ] PDF and CSV export for all dashboard views (FR-604)
- [ ] Monthly Health Report PDF generation (FR-503)
- [ ] Exportable audit log (DR-02)

### Integrations
- [ ] Slack integration: issue created, PR opened, PR awaiting review, weekly digest (FR-701)
- [ ] Email digest (weekly summary) (FR-702)
- [ ] GitHub Checks integration for inline PR feedback (FR-703)

### Learning Loop — Medium & Slow Cycles
- [ ] `MediumLearningGraph` (LangGraph): cohort analysis, false positive recalibration (FR-502)
- [ ] `SlowLearningGraph` (LangGraph): ADR re-ingestion, CMG baseline update, debt recalculation (FR-503)

### AI Evaluation
- [ ] Promptfoo test suite for all agent prompts (analysis agents, fix agents, meta-judge)
- [ ] Regression tests for issue detection quality and fix strategy selection

**Phase 4 Gate:**
- All dashboard views operational and exportable
- False positive rate < 8% on pilot repos
- Slack and GitHub Checks integrations live

---

## Phase 5 — Enterprise & V1

**Goal:** Enterprise-grade features — multi-VCS, SSO, GitHub Enterprise, Jira/Linear sync, SOC 2 audit readiness.

### V1 Features
- [ ] Jira / Linear bidirectional sync (FR-704)
- [ ] SAML 2.0 + OIDC SSO with IDP group → RBAC role mapping (IR-05)
- [ ] GitHub Enterprise Server support (version 3.8+) (IR-01)
- [ ] GitLab + Bitbucket provider support (`@gitbeaker/rest`, `bitbucket` SDK)
- [ ] Multi-repo CMG: cross-repository pattern detection (BR-06)
- [ ] `.cortex.yml` full configuration-as-code (UX-06)
- [ ] Token budget enforcement + per-run token usage dashboard (AR-05)

### Optional: Issue Synthesizer Debate Mode (AutoGen)
- [ ] Implement AutoGen Debate Mode for Issue Synthesizer (FR-202)
- [ ] A/B test: standard vs. debate mode false positive rate on pilot repos
- [ ] Enable by default if false positive rate drops > 3 percentage points

### Quality & Compliance
- [ ] SOC 2 Type II audit preparation (SC-07)
- [ ] GDPR compliance for EU client data (SC-07)
- [ ] Data export API for all client data (DR-02)
- [ ] Cryptographic data deletion on offboarding (DR-03)

### V1 Acceptance Criteria
- [ ] Cortex PR merge rate > 75% on pilot repos after 60 days
- [ ] False positive rate < 8%
- [ ] Reviewer DNA demonstrably improves merge rate (A/B test)
- [ ] All V1 integrations operational
- [ ] Tree-sitter AST parsing extended to Rust, C#, Kotlin

---

## Phase 6 — Predictive Intelligence (V2)

**Goal:** Move from reactive detection to proactive forecasting. Risk prediction, compound tech debt scheduler, and cross-repo intelligence.

### V2 Features
- [ ] **Risk Forecaster:** Predict the category of a production-impacting issue ≥ 7 days before it manifests, using CMG trajectory + historical incident patterns
- [ ] **Tech Debt Compound Interest Scheduler:** Sprint-level debt repayment recommendations with ROI analysis per item (FR-603 extension)
- [ ] **Cross-repo Intelligence:** CMG federation across connected repositories; detect shared vulnerability patterns and architectural drift spreading across services
- [ ] **External Signal API (production incidents):** Ingest Sentry/Datadog alerts as feedback signals directly into the learning loop (FR-506)
- [ ] **Advanced Reviewer DNA:** Cohort-level behavioral models; detect reviewer style drift over time

### V2 Acceptance Criteria
- [ ] Risk Forecaster correctly predicts issue category ≥ 7 days in advance on ≥ 3 pilot clients
- [ ] Tech debt scheduler recommendations accepted by engineering leads on ≥ 2 pilot clients
- [ ] Cross-repo CMG detects patterns across ≥ 2 connected repos
- [ ] Confidence score calibration error < 5%
- [ ] Fix PR merge rate > 88%
- [ ] False positive rate < 5%
