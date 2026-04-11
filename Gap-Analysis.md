# Cortex — Gap Analysis

This document identifies discrepancies, missing components, and architectural gaps between the Product Requirements, API Contracts, and Wireframes/Design System.

---

## 🚦 Gap Tracking

| ID | Description | Source | Status |
|----|-------------|--------|--------|
| GAP-001 | Missing UI for Organization & Workspace Settings (Integrations, Members, Audit Log, Billing) | FR-601, FR-704 | **Resolved** |
| GAP-002 | Missing detailed Architecture Intent / Structural Violation drill-down view | FR-601, FR-605 | **Resolved** |
| GAP-003 | Missing detailed Tech Debt Amortization & ROI visualization | FR-603 | **Resolved** |
| GAP-004 | Missing detailed Health KPI drill-down (MTTD, MTTF, Defect Escape Rate) | FR-602 | **Resolved** |
| GAP-005 | Missing API endpoint for external feedback signals (e.g., production incidents) | FR-506 | **Resolved** |
| GAP-006 | Missing Billing/Subscription data models and management endpoints | FR-601, FR-604 | **Resolved** |
| GAP-007 | Discrepancy: UI has "Mark as False Positive" but API only has "Snooze" endpoint | FR-206, UI-Detail | **Resolved** |
| GAP-008 | Missing detailed Audit Log entry data model (actor, context, action payload) | DR-01 | **Resolved** |
| GAP-009 | Missing UI/API for managing `.cortex.yml` configuration-as-code | UX-06 | **Resolved** |
| GAP-010 | Missing SSO/Identity Provider group mapping endpoints for RBAC | IR-05 | **Resolved** |
| GAP-011 | Missing API/UI for human-escalation logic when fixes fail tournament | AR-06 | **Resolved** |
| GAP-012 | Support for GitLab/Bitbucket in API models (currently GitHub-centric) | Tech-Stack | **Resolved** |
| GAP-013 | Tech-Stack specified "Custom NestJS Services" for orchestration but provided no design — no framework selected | Tech-Stack.md §4 | **Resolved** |
| GAP-014 | AR-01 (configurable LLM per agent) and AR-02 (intelligent context assembly) had no implementation strategy | Requirements.md §8 | **Resolved** |
| GAP-015 | Architecture.md and Agent-Design.md were empty placeholders — two-service boundary undefined | Wiki | **Resolved** |
| GAP-016 | No Python microservice defined despite Python-only frameworks (CrewAI, AutoGen) being required | Tech-Stack.md, Architecture.md | **Resolved** |

---

## 🔍 Detailed Analysis & Solutions

### 1. Missing Settings & Billing (GAP-001, 006, 010)
- **Solution**: Implemented `Subscription`, `Member` (with RBAC roles), and `AuditLogEntry` models in `API-Contracts.md`. Added `/api/v1/settings/*` endpoints for management.
- **UI**: Added **Wireframe #9: Organization Settings** showing member lists, integration cards, and usage-based billing metrics.

### 2. Deep-Dive Visualizations (GAP-002, 003, 004)
- **Solution**: Added time-series trend data and ROI metrics to the `Health & Insights` API section.
- **UI**: Added **Wireframe #10: Architecture & Tech Debt Drill-down** featuring structural violation charts and amortization schedules.

### 3. External Feedback Loop (GAP-005, 007)
- **Solution**: Added `ExternalSignal` model and `/api/v1/signals/ingest` endpoint. Consolidated issue feedback into a unified `/api/v1/repos/:owner/:repo/issues/:id/feedback` endpoint supporting `SNOOZE`, `FALSE_POSITIVE`, and `REJECT`.

### 4. Configuration-as-Code (GAP-009)
- **Solution**: Added `/api/v1/repos/:owner/:repo/config` GET/PATCH endpoints.
- **UI**: Added **Wireframe #11: .cortex.yml Editor** featuring a professional code editor with schema validation.

### 5. Multi-VCS & Escalation (GAP-011, 012)
- **Solution**: Updated `Repository` model to use string-based `externalId` and a `provider` enum (`GITHUB`, `GITLAB`, `BITBUCKET`). Added `IssueEscalation` model and `/escalate` endpoint for human-in-the-loop fallback.

---

### 6. AI Orchestration Framework Decisions (GAP-013 through GAP-016)

- **GAP-013 — Orchestration framework:** "Custom NestJS Services" was a placeholder. **Resolution:** LangGraph (Python) is adopted as the pipeline orchestrator, providing state machine graphs, Redis-backed checkpointing, human-in-the-loop interrupts, and parallel fan-out/fan-in for the Analysis Pipeline, Fix Tournament, and all three Learning Loop cycles.

- **GAP-014 — LLM interface + context assembly:** No implementation strategy existed for AR-01 (configurable LLM per agent type) or AR-02 (intelligent context assembly). **Resolution:** LangChain is adopted as the foundational AI toolkit — unified LLM interface for Anthropic/OpenAI/Google (AR-01), `ContextualCompressionRetriever` with Qdrant + Neo4j backends for context assembly (AR-02), and `CortexAuditCallback` for complete agent decision logging (AR-03).

- **GAP-015 — Architecture and Agent Design documents:** Both were empty. **Resolution:** `Architecture.md` now defines the full two-service architecture, all three core workflow graphs, data layer responsibilities, security boundaries, and deployment topology. `Agent-Design.md` defines the full agent taxonomy, CrewAI crew definitions, LangGraph graphs, AutoGen conversation patterns, tool library, sandbox isolation, and model configuration.

- **GAP-016 — Python microservice boundary:** CrewAI and AutoGen are Python-only frameworks with no official TypeScript equivalents. **Resolution:** A dedicated `cortex-agent-runner` Python microservice is introduced. All AI orchestration runs here. `cortex-service` (NestJS) communicates with it exclusively via BullMQ job queues, preserving the TypeScript stack for all non-AI concerns.

---

## 🛠️ Next Steps
1. Begin Phase 1 (Foundation & Infrastructure) per `Roadmap.md`.
2. Scaffold `cortex-agent-runner` Python project with LangGraph, LangChain, CrewAI, and AutoGen dependencies.
3. Scaffold `cortex-service` NestJS project with Prisma schema and BullMQ producers.
4. Wire Docker Compose environment for local development across all services.
