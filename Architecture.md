# Architecture

This document describes the technical architecture of the Cortex platform — service boundaries, AI orchestration design, core workflow graphs, data layer responsibilities, and security boundaries.

---

## 1. System Overview

Cortex is a **two-service platform**:

| Service | Language / Runtime | Primary Responsibility |
|---------|--------------------|----------------------|
| `cortex-service` | TypeScript / Node.js / NestJS | API server, webhook handler, GitHub integration, BullMQ job producer, Prisma/PostgreSQL operations, notification dispatch |
| `cortex-agent-runner` | Python | All AI orchestration — LangGraph pipelines, CrewAI agent crews, AutoGen conversations, LangChain LLM calls |

**Communication boundary:** `cortex-service` enqueues jobs to BullMQ (Redis). `cortex-agent-runner` consumes and processes those jobs. Results are written directly to PostgreSQL. Job completion events wake `cortex-service` for downstream actions (create GitHub issue, open PR, send notification).

This separation exists because the Python AI ecosystem (LangGraph, CrewAI, AutoGen, LangChain) is significantly more mature for complex multi-agent orchestration than equivalent JS/TS libraries. All non-AI concerns remain in the well-established NestJS TypeScript stack.

---

## 2. Service Map

```
[GitHub]
   │  (webhook: pull_request.closed merged)
   ▼
[cortex-service]  ◄──── REST API ────►  [cortex-web (Next.js)]
   │  (NestJS)                              Auth.js · TanStack Query
   │
   ▼
[Redis / BullMQ]  ──── job queue ────►  [cortex-agent-runner (Python)]
                                              │
                                              ├── LangGraph  (pipeline graphs)
                                              ├── LangChain  (LLM · prompts · vector search)
                                              ├── CrewAI     (role-based agent crews)
                                              └── AutoGen    (conversational refinement)
                                              │
                                    ┌─────────┼──────────┐
                               [PostgreSQL] [Neo4j]   [Qdrant]
                               (metadata)  (CMG)    (vector index)
```

---

## 3. Analysis Pipeline

**Trigger:** GitHub `pull_request.closed` (merged) webhook received by `cortex-service`.

### Control Flow

```
cortex-service:
  1. Validate GitHub webhook signature (HMAC-SHA256)
  2. Create AnalysisRun record  →  status: QUEUED
  3. Enqueue AnalysisJob { repoId, commitHash, diff, prevCommitHash }

──────────────────────────────────────────────────
cortex-agent-runner  [LangGraph: AnalysisPipelineGraph]
──────────────────────────────────────────────────
State: { repoId, diff, commitHash, cmgSnapshot, semanticContext, detections[], issues[] }

  [ingestDiff]            parse diff, identify changed files + symbols
        ↓
  [parseAST]              Tree-sitter AST extraction for changed files
        ↓
  [updateSemanticIndex]   incremental Qdrant upsert (embeddings for changed entities)
        ↓
  [updateCMG]             Neo4j: update change frequency, dependency graph, health deltas
        ↓
  [assembleContext]       LangChain: Qdrant top-k retrieval + Neo4j CMG graph slice
        ↓
  ┌──────────┬────────────────┬────────────┬──────────┬──────────┐
  [historian] [archaeologist]  [architect]  [sentinel] [profiler]   ← parallel fan-out
  └──────────┴────────────────┴────────────┴──────────┴──────────┘
        ↓  (all detections appended to shared state)
  [issueSynthesizer]      semantic deduplication + 5-dimension scoring
        ↓
  [scoreAndFilter]        apply minimum threshold; discard below-threshold detections
        ↓
  [createGitHubIssues]    write to PostgreSQL + POST to GitHub Issues API
        ↓ END

──────────────────────────────────────────────────
cortex-service:
  4. Receive job completion event
  5. Update AnalysisRun status → COMPLETED
  6. Dispatch Slack / email notifications (per severity threshold)
```

---

## 4. Fix Tournament Pipeline

**Trigger:** Issue approved for fixing — autonomy level check passes in `cortex-service`, which enqueues a `FixTournamentJob`.

### Control Flow

```
cortex-agent-runner  [LangGraph: FixTournamentGraph]
State: { issueId, issue, repoContext, candidates[], validationResults{}, winner, prUrl, round }

  [loadIssueContext]        fetch Issue, CausalChain, affected files from PostgreSQL
        ↓
  [assembleFixContext]       LangChain: Qdrant semantic search + Neo4j CMG traversal
        ↓
  ┌───────────────┬───────────────┬─────────────────┬─────────────┬─────────────┐
  [fixMinimal]   [fixRefactor]  [fixDefensive]    [fixPerf?]   [fixSecurity?]  ← parallel
  (CrewAI)       (CrewAI)       (CrewAI)           (CrewAI)     (CrewAI)
  └───────────────┴───────────────┴─────────────────┴─────────────┴─────────────┘
        ↓  (for each candidate, run validation sub-graph in parallel)

  ── Validation Sub-Graph (per candidate, in sandboxed container) ──
  [syntaxCheck] → [runTestSuite] → [lintCheck] → [blastRadiusCheck] → [regressionCheck] → [secretScan]
  Conditional edge: any step fails → discard candidate (removed from state)
  ─────────────────────────────────────────────────────────────────

        ↓  (only passing candidates advance)
  [reviewerSimulator]       LangChain: predict approval likelihood per candidate
        ↓
  [metaJudge]               LangChain: weighted scoring → select winner
        ↓
  [openPR]                  create branch, commit fix, open GitHub PR
        ↓
  ⏸  INTERRUPT              graph pauses — awaiting PR outcome webhook

  ── On PR MERGED ──────────────────────────────────────────────────
  [updateReviewerDNA]       update reviewer behavioral model in PostgreSQL
  [fastLearningCycle]       confidence weights + fix strategy success rate updates
  END

  ── On PR REJECTED ────────────────────────────────────────────────
  [captureRejection]        parse review comments, classify rejection reason
  [fixRefinementLoop]       AutoGen GroupChat — up to 3 revision cycles
    → if revised fix passes validation: re-enter at [metaJudge]
    → if all rounds exhausted:
  [humanEscalation]         label issue `cortex-needs-human` + notify team (AR-06)
  END
```

### Fix Validation Sub-Graph (detail)

Each fix candidate runs its own instance of this sub-graph inside an **ephemeral sandboxed container** (SC-03). Steps execute sequentially; the first failure discards the candidate:

| Step | Check | Pass Condition |
|------|-------|---------------|
| `syntaxCheck` | Language parser | Zero syntax errors |
| `runTestSuite` | Full test suite via CI | Zero new test failures |
| `lintCheck` | ESLint / Pylint / golangci-lint | Zero new warnings ≥ WARNING severity |
| `blastRadiusCheck` | CMG blast radius re-assessment | Fix must not increase blast radius |
| `regressionCheck` | Compare against closed Cortex issues | No previously resolved issues reintroduced |
| `secretScan` | Gitleaks | Zero secrets or credentials introduced |

---

## 5. Learning Loop Architecture

Three independent LangGraph graphs, each triggered on a different schedule via BullMQ `repeat` jobs from `cortex-service`.

### Fast Cycle (per PR outcome)

- **Trigger:** PR merge or rejection webhook → enqueues `FastLearningJob`
- **Latency target:** < 2 minutes
- **Updates:** Reviewer DNA model, fix strategy success rates per issue category, issue classification confidence weights (FR-501)

### Medium Cycle (weekly)

- **Trigger:** Weekly BullMQ cron (configurable, default Sunday 02:00 UTC)
- **Input:** Cohort of all Cortex PRs closed in the last 7 days
- **Updates:** False positive thresholds per issue category, impact scoring weights, fix confidence score calibration (predicted vs. actual merge rate) (FR-502)

### Slow Cycle (monthly)

- **Trigger:** Monthly BullMQ cron (1st of month, 03:00 UTC)
- **Actions:** Re-ingest ADRs, README, and inline documentation into the architectural intent model; update CMG health baseline to reflect legitimate codebase evolution; recalculate tech debt compound interest rates; generate monthly Health Report PDF for stakeholder export (FR-503)

---

## 6. Data Layer

| Store | Role | Key Contents |
|-------|------|-------------|
| **PostgreSQL** (via Prisma) | Primary relational store | Organization, Repository, AnalysisRun, Issue, PullRequest, Member, Subscription, AuditLogEntry, AgentDecision, FeedbackSignal |
| **Neo4j** | Codebase Memory Graph | Module nodes, dependency edges, health scores per node, change frequency history, contributor patterns, bug cluster history |
| **Qdrant** | Semantic Index | Code entity embeddings (functions, classes, modules, API surfaces) — used for context assembly by all agents |
| **Redis** | BullMQ queues + LangGraph checkpoints | Pending/active jobs, in-progress LangGraph graph state, short-lived analysis result cache |

### LangGraph Checkpointing

LangGraph persists graph state to Redis at every node boundary. If `cortex-agent-runner` crashes mid-tournament, the graph **resumes from the last completed node** on pod restart — no work is duplicated or lost. This satisfies the reliability targets (§5.2 of Requirements.md) without requiring custom retry logic.

---

## 7. Security Architecture

| Requirement | Implementation |
|-------------|---------------|
| Code isolation (SC-01, SC-03) | Fix candidates run in ephemeral Docker containers with no external network access; torn down after each candidate's validation run |
| Blast radius gating (SC-05) | LangGraph conditional edge: if blast radius > configured threshold → route to `requireHumanApproval` node, bypassing autonomy level setting |
| Audit trail (SC-04) | LangChain `CortexAuditCallback` logs every LLM call (model, full prompt, full response, token counts, latency) to PostgreSQL `AgentDecision`. LangGraph run history captures all state transitions. |
| Secret scanning (SC-06) | Gitleaks runs as `secretScan` step in Fix Validation sub-graph before any PR is opened |
| No new dependency injection (SC-08) | `blastRadiusCheck` node verifies all generated imports exist in the client's package manifest |
| Security vulnerability disclosure (SC-06) | Sentinel agent detection of CRITICAL/HIGH CVEs triggers a private GitHub Security Advisory in addition to the standard GitHub Issue |

---

## 8. Deployment Topology

```
┌────────────────────────────────────────────────────────────────┐
│  Kubernetes Cluster  (or Docker Compose for local dev)         │
│                                                                │
│  [Traefik ingress + automatic TLS]                             │
│       ├── cortex-web (Next.js)           1–N replicas          │
│       └── cortex-service (NestJS)        1–N replicas          │
│                     │                                          │
│               Redis (BullMQ + LangGraph checkpoints)           │
│                     │                                          │
│        cortex-agent-runner (Python)      1–N replicas *        │
│               ├── [sandbox containers]   ephemeral, per fix    │
│               │                                                │
│  PostgreSQL   │   Neo4j   │   Qdrant   │   Object Storage      │
│  (primary DB) │   (CMG)   │  (vectors) │   (S3-compatible)     │
└────────────────────────────────────────────────────────────────┘

* cortex-agent-runner scales horizontally via K8s HPA.
  Each pod processes independent BullMQ jobs.
  LangGraph checkpoint state in Redis prevents duplicate processing.
```

### Minimum Resource Requirements (Self-Hosted)

| Component | Min Spec |
|-----------|---------|
| cortex-service | 4 vCPU, 8 GB RAM |
| cortex-agent-runner nodes | 8 vCPU, 16 GB RAM per node, minimum 2 nodes |
| Qdrant (vector DB) | 8 vCPU, 32 GB RAM, 500 GB SSD |
| Neo4j (CMG) | 4 vCPU, 16 GB RAM, 200 GB SSD |
| PostgreSQL | 4 vCPU, 8 GB RAM, 100 GB SSD |
| Redis | 2 vCPU, 4 GB RAM |
| Object storage | 1 TB minimum (S3-compatible) |
