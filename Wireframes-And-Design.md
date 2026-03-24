# Cortex — Wireframes & Design System

This document outlines the visual identity, design system, and wireframes for the Cortex platform.

---

## 🎨 Design System: "Neural Precision"

The design system for Cortex, codenamed **Neural Precision**, reflects its identity as an autonomous, high-intelligence platform. It balances high-tech aesthetics with clarity and reliability.

### 🎯 Creative Direction
**Visual Feeling**: "The Ghost in the Machine." The interface should feel alive but disciplined. It uses deep blacks and midnights to represent the codebase "void," with vibrant, glowing accents representing the intelligence (agents) navigating and fixing it.
**Cultural Touchpoints**: *Blade Runner 2049* (atmospheric precision), *Minority Report* (data visualization), and modern high-end IDEs (JetBrains, VS Code).

### 📐 Design Specifications

#### Color Palette (Tech-Forward Archetype)
- **Primary/Action**: Electric Indigo `#6366F1` (The "spark" of intelligence)
- **Accent/Secondary**: Neon Cyan `#22D3EE` (The "healing" force)
- **Surface Scale**:
    - **Background**: Midnight Deep `#020617`
    - **Cards/Navigation**: Slate Dark `#0F172A`
    - **Elevated/Hover**: Slate Light `#1E293B`
- **Semantic Colors**:
    - **Success**: Emerald Glow `#10B981`
    - **Warning**: Amber Glow `#F59E0B`
    - **Error/Risk**: Rose Glow `#F43F5E`

#### Typography (Modern Tech Pairing)
- **Display/Headers**: **Space Grotesk** (Geometric, tech-y, high impact)
    - *H1*: 48px / 700 weight / -1px tracking
    - *H2*: 32px / 600 weight / -0.5px tracking
- **Body/UI**: **IBM Plex Sans** (Clear, legible, professional)
    - *Body*: 16px / 400 weight / 1.6 line-height
    - *Mono*: 14px (For code snippets and IDs)

#### Grid & Layout
- **Container**: 12-column grid, max-width 1440px.
- **Gutters**: 24px.
- **Sidebars**: 280px fixed width for global and repo-level navigation.
- **Spacing Scale**: 4px base (4, 8, 12, 16, 24, 32, 48, 64).

#### UI Components (Shadcn UI based)
- **Cards**: Subtle border `#1E293B`, rounded-lg (8px).
- **Buttons**: Rounded-md (6px), primary with subtle outer glow.
- **Indicators**: Pulsing glows for active agent analysis.

---

## 📐 Wireframes

*The following wireframes visualize the core user journeys and screens. All designs follow the **Neural Precision** design system.*

### 1. Landing Page (`/`)
*The entry point for new users, focusing on the "Autonomous Codebase Intelligence" value proposition.*

![Landing Page](images/wireframe_for_cortex_landing_pag.png)

- **Key Elements**: Hero section with "Autonomous Codebase Intelligence" title, CTA to "Connect GitHub," feature grid highlighting monitoring, detection, and fixes.

### 2. Auth Sign-in (`/auth/signin`)
*The entry point for user authentication via VCS providers.*

![Auth Sign-in](images/wireframe_for_cortex_auth_signin.png)

- **Key Elements**: Centered sign-in card with buttons for GitHub, GitLab, and Bitbucket. Secure connection branding.

### 3. Onboarding (`/onboarding`)
*The setup flow for new organizations to connect their repositories and configure autonomy.*

![Onboarding](images/wireframe_for_onboarding_onboard.png)

- **Key Elements**: Multi-step indicator, GitHub App installation status, repository selection list, and autonomy level configuration (Observation vs. Full Fix Mode).

### 4. Global Dashboard (`/dashboard`)
*The high-level overview for the entire organization.*

![Global Dashboard](images/wireframe_for_global_dashboard_d.png)

- **Key Elements**: Global Health Score (0-100), Active Issue Summary cards, Recent PR Activity feed, and sidebar navigation.

### 5. Repository List (`/repos`)
*A comprehensive view of all connected repositories and their health.*

![Repository List](images/wireframe_for_repository_list_re.png)

- **Key Elements**: Repository cards with individual health scores, issue counts (Severity: High/Medium/Low), and Architecture Drift indicators.

### 6. Repository Dashboard (`/repos/[owner]/[repo]`)
*The deep-dive view for a single repository.*

![Repository Dashboard](images/wireframe_for_repository_dashboa.png)

- **Key Elements**: Repository KPIs (MTTD, MTTF), Health Trend charts (30-day view), active issue summaries, and repo-specific navigation.

### 7. Issues List (`/repos/[owner]/[repo]/issues`)
*Filterable list of all Cortex-detected issues for the repository.*

![Issues List](images/wireframe_for_cortex_issues_list.png)

- **Key Elements**: Issue cards with severity indicators, status badges, and quick actions for triaging.

### 8. Issue Detail (`/repos/[owner]/[repo]/issues/[id]`)
*A detailed analysis of a specific detected issue.*

![Issue Detail](images/wireframe_for_issue_detail_repos.png)

- **Key Elements**: Root Cause Analysis (RCA), interactive Causal Chain visualization, Confidence Score tables, and action buttons for generating fix PRs.

### 9. PR History (`/repos/[owner]/[repo]/pull-requests`)
*History and status of all Cortex-generated pull requests.*

![PR History](images/wireframe_for_cortex_pr_history_.png)

- **Key Elements**: List of PRs with status indicators (Merged, Closed, Conflict), confidence scores, and test results.

### 10. PR Detail (`/repos/[owner]/[repo]/pull-requests/[id]`)
*A detailed view of a specific fix pull request.*

![PR Detail](images/wireframe_for_pr_detail_reposown.png)

- **Key Elements**: Meta-Judge selection rationale, Reviewer Simulator output (Predicted Approval Likelihood), test results summary, and link to GitHub PR.

### 11. Health KPI Drill-down (`/repos/[owner]/[repo]/health`)
*Detailed performance metrics for the autonomous loop.*

![Health KPI Drill-down](images/wireframe_for_cortex_health_kpi_.png)

- **Key Elements**: Time-series charts for MTTD (Mean Time to Detect), MTTF (Mean Time to Fix), and Defect Escape Rate. Comparison views of agent performance across different repositories.

### 12. Architecture & Tech Debt Drill-down (`/repos/[owner]/[repo]/architecture`, `/repos/[owner]/[repo]/tech-debt`)
*Advanced data visualization for structural drift and debt ROI.*

![Architecture & Tech Debt Drill-down](images/wireframe_for_architecture_and_t.png)

- **Key Elements**: Structural violation history charts, intent drift markers on codebase nodes, tech debt amortization schedules, and ROI-based repayment recommendations.

### 13. Repository Settings (`/repos/[owner]/[repo]/settings`)
*Repository-specific configuration (Autonomy levels, branch targets, CI/CD integration).*

![Repository Settings](images/wireframe_for_cortex_repository__1.png)

- **Key Elements**: Autonomy mode toggle, branch configuration, and integration settings.

### 14. Organization Settings (`/settings`)
*Management of members, integrations, billing, and audit logs.*

![Organization Settings](images/wireframe_for_organization_setti.png)

- **Key Elements**: Tabbed navigation (Members, Integrations, Billing, Audit Log), RBAC role management, integration cards (Slack, Jira, Sentry), and usage-based billing metrics.

### 15. .cortex.yml Editor (`/repos/[owner]/[repo]/config`)
*Configuration-as-code management via the dashboard.*

![.cortex.yml Editor](images/wireframe_for_cortexyml_editor_r.png)

- **Key Elements**: Monaco-style YAML editor with schema validation, configuration documentation sidebar, and "Save & Re-analyze" trigger.

---

## 🚦 Error & Loading States

*All screens implement consistent error and loading patterns to ensure a professional user experience.*

### Loading States
*Skeleton screens and high-tech pulsing animations are used during data fetching.*

![Dashboard Loading](images/wireframe_for_cortex_global_dash.png)
![Repository List Loading](images/wireframe_for_cortex_repository_.png)
![Issue Detail Loading](images/wireframe_for_cortex_issue_detai.png)

### Error States
*Clear, actionable error messages with high-contrast semantic coloring.*

![Auth Error](images/wireframe_for_cortex_auth_error_.png)
![404 Page](images/wireframe_for_cortex_404_not_fou.png)
![Dashboard Error](images/wireframe_for_cortex_global_dash_1.png)

