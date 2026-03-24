# Frontend Routes

This document defines the frontend routes for the Cortex platform, aligned with the functional requirements and technical stack (Next.js App Router).

## 1. Public & Auth Routes
- `/`: Landing page / Home.
- `/auth/signin`: Authentication page (NextAuth integration for GitHub, GitLab, Bitbucket).
- `/auth/error`: Error handling for authentication failures.
- `/404`: Custom "Not Found" page.

## 2. Onboarding
- `/onboarding`: Initial setup flow for connecting GitHub repositories and installing the GitHub App.

## 3. Core Dashboard
- `/dashboard`: Global overview for the organization (Aggregate health scores, active issue counts, recent PR activity across all repos).
- `/repos`: Comprehensive list of all connected repositories with health and drift indicators.

## 4. Repository Management
- `/repos/[owner]/[repo]`: Main repository dashboard (KPIs, health trend line, active issue summaries).
- `/repos/[owner]/[repo]/issues`: Filterable list of all Cortex-detected issues for the repository.
- `/repos/[owner]/[repo]/issues/[id]`: Deep dive into a specific issue, including:
    - Root Cause Analysis (RCA)
    - Causal Chain visualization
    - Confidence scores
    - Suggested fix strategies
- `/repos/[owner]/[repo]/pull-requests`: History and status of all Cortex-generated pull requests.
- `/repos/[owner]/[repo]/pull-requests/[id]`: Detailed view of a specific fix PR, meta-judge selection rationale, and reviewer simulator output.
- `/repos/[owner]/[repo]/health`: Detailed KPI drill-down (MTTD, MTTF, defect escape rate).
- `/repos/[owner]/[repo]/tech-debt`: Tech debt amortization view, repayment schedule, and ROI analysis.
- `/repos/[owner]/[repo]/architecture`: Architectural intent drift analysis and structural violation history.
- `/repos/[owner]/[repo]/settings`: Repository-specific configuration (Autonomy levels, branch targets, CI/CD integration).

## 5. Organization & Workspace Settings
- `/settings`: General organization configuration (Name, profile).
- `/settings/integrations`: Management of external connections (Slack, Jira, Linear, etc.).
- `/settings/members`: Role-based access control and Reviewer DNA profiles for team members.
- `/settings/audit-log`: Searchable archive of all platform actions and agent decision logs.
- `/settings/billing`: Usage metrics and subscription management (SaaS deployment only).

---
*Derived from Cortex Client Requirements Document v1.0 and Tech Stack specifications.*
