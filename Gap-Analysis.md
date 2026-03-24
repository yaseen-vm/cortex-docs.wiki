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

## 🛠️ Next Steps
1. Finalize the `Architecture.md` and `Agent-Design.md` documents to align with these resolved contracts.
2. Prepare for the prototype implementation phase based on the validated API and UI designs.
