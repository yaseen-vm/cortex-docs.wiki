# Cortex — API Contracts

This document defines the core data models and API contracts for the Cortex platform, enabling a Contract-Driven Coding workflow between the NestJS backend and Next.js frontend.

---

## 🏗️ Core Data Models (Zod/Prisma Schemas)

### 1. Organization & Repository
```typescript
interface Organization {
  id: string; // UUID
  name: string;
  slug: string; // github-org-name
  avatarUrl?: string;
  subscription?: Subscription;
  createdAt: Date;
  updatedAt: Date;
}

interface Repository {
  id: string;
  orgId: string;
  externalId: string; // Changed to string for multi-VCS (GitHub, GitLab, Bitbucket IDs)
  provider: 'GITHUB' | 'GITLAB' | 'BITBUCKET';
  name: string;
  fullName: string; // owner/repo
  description?: string;
  language: string;
  healthScore: number; // 0-100
  architectureDrift: 'Low' | 'Medium' | 'High';
  lastAnalysisAt?: Date;
  autonomyLevel: 'OBSERVATION' | 'FIX_MODE' | 'FULL_AUTONOMY';
  branchTargets: string[]; // e.g., ["main", "develop"]
  configPath: string; // Default: .cortex.yml
}
```

### 2. Analysis & Issues
```typescript
interface AnalysisRun {
  id: string;
  repoId: string;
  triggerEvent: 'PR_MERGE' | 'MANUAL' | 'SCHEDULED';
  status: 'QUEUED' | 'IN_PROGRESS' | 'COMPLETED' | 'FAILED';
  startedAt: Date;
  completedAt?: Date;
  tokenUsage: number;
  commitHash: string;
}

interface Issue {
  id: string;
  repoId: string;
  externalIssueId?: string; // Number or String ID
  type: 'BUG' | 'SECURITY' | 'PERFORMANCE' | 'ARCHITECTURE' | 'CODE_SMELL' | 'DEBT';
  severity: 'CRITICAL' | 'HIGH' | 'MEDIUM' | 'LOW';
  title: string;
  summary: string;
  rootCause: string;
  causalChain: CausalNode[];
  impactAssessment: {
    blastRadius: number;
    riskScore: number;
    description: string;
  };
  confidence: {
    score: number; // 0-100
    explanation: string;
  };
  status: 'OPEN' | 'FIXING' | 'VALIDATING' | 'FIXED' | 'SNOOZED' | 'IGNORED' | 'FALSE_POSITIVE' | 'ESCALATED';
  escalation?: IssueEscalation;
  createdAt: Date;
}

interface IssueEscalation {
  reason: string;
  attemptedFixes: number;
  lastAttemptLog: string;
  assignedTo?: string; // Member ID
  escalatedAt: Date;
}

interface CausalNode {
  id: string;
  type: 'COMMIT' | 'FILE' | 'PATTERN' | 'DECISION';
  description: string;
  metadata?: Record<string, any>;
}
```

### 3. Pull Requests & Fixes
```typescript
interface PullRequest {
  id: string;
  issueId: string;
  externalPrId: string;
  branchName: string;
  status: 'OPEN' | 'MERGED' | 'CLOSED' | 'CONFLICT';
  metaJudgeRationale: string;
  confidenceScores: {
    semanticCorrectness: number;
    testCoverageImpact: number;
    blastRadius: number;
    breakingChangeProb: number;
    reviewerApprovalLikelihood: number;
  };
  reviewerSimulator: {
    approvalLikelihood: number;
    predictedConcerns: string[];
  };
  testResults: {
    passed: number;
    failed: number;
    coverageDelta: number;
  };
  createdAt: Date;
}
```

### 4. Settings, Billing & Admin
```typescript
interface Member {
  id: string;
  orgId: string;
  email: string;
  name: string;
  role: 'OWNER' | 'ADMIN' | 'ENGINEER' | 'VIEWER';
  reviewerDNA?: {
    approvalRate: number;
    preferredStyle: 'CONSERVATIVE' | 'AGGRESSIVE';
    expertise: string[];
  };
}

interface Subscription {
  plan: 'FREE' | 'PRO' | 'ENTERPRISE';
  status: 'ACTIVE' | 'PAST_DUE' | 'CANCELED';
  currentPeriodEnd: Date;
  usageLimits: {
    repoLimit: number;
    analysisLimit: number;
    tokenBudget: number;
  };
  currentUsage: {
    repos: number;
    analysesThisMonth: number;
    tokensThisMonth: number;
  };
}

interface AuditLogEntry {
  id: string;
  orgId: string;
  actor: {
    id: string;
    type: 'USER' | 'SYSTEM' | 'AGENT';
    name: string;
  };
  action: string; // e.g., "REPO_CONNECT", "FIX_PR_OPENED"
  context: {
    ipAddress?: string;
    userAgent?: string;
    resourceId?: string;
    resourceType?: string;
  };
  payload: Record<string, any>;
  timestamp: Date;
}

interface ExternalSignal {
  id: string;
  repoId: string;
  source: 'PRODUCTION_INCIDENT' | 'SENTRY' | 'DATADOG' | 'MANUAL';
  severity: 'HIGH' | 'MEDIUM' | 'LOW';
  description: string;
  metadata: Record<string, any>;
  timestamp: Date;
}
```

---

## 📡 API Endpoints (v1)

### 1. Global Dashboard
- **`GET /api/v1/dashboard/stats`**
  - Returns aggregate health scores, active issue counts, and recent PR success rates across the org.
- **`GET /api/v1/dashboard/activity`**
  - Returns a feed of recent analysis runs and Cortex actions.

### 2. Repository Management
- **`GET /api/v1/repos`**
  - List all connected repositories with current health indicators.
- **`GET /api/v1/repos/:owner/:repo`**
  - Fetch detailed dashboard data for a specific repository.
- **`GET /api/v1/repos/:owner/:repo/config`**
  - Retrieve the current `.cortex.yml` content.
- **`PATCH /api/v1/repos/:owner/:repo/config`**
  - Update repository configuration via the dashboard.
- **`PATCH /api/v1/repos/:owner/:repo/settings`**
  - Update repository-specific settings (autonomy, branches).

### 3. Issues API
- **`GET /api/v1/repos/:owner/:repo/issues`**
  - Query issues with filters (type, severity, status).
- **`GET /api/v1/repos/:owner/:repo/issues/:id`**
  - Fetch full RCA, Causal Chain, and confidence data for an issue.
- **`POST /api/v1/repos/:owner/:repo/issues/:id/fix`**
  - Manually trigger the Fix Tournament for an issue.
- **`POST /api/v1/repos/:owner/:repo/issues/:id/feedback`**
  - Body: `{ type: 'SNOOZE' | 'FALSE_POSITIVE' | 'REJECT', durationDays?: number, reason?: string }`
- **`POST /api/v1/repos/:owner/:repo/issues/:id/escalate`**
  - Manually escalate an issue to a human reviewer.

### 4. Pull Requests API
- **`GET /api/v1/repos/:owner/:repo/pull-requests`**
  - List all Cortex-generated PRs for the repo.
- **`GET /api/v1/repos/:owner/:repo/pull-requests/:id`**
  - Fetch meta-judge rationale, simulations, and validation results.

### 5. Health & Insights
- **`GET /api/v1/repos/:owner/:repo/health/trends`**
  - Time-series data for health scores and KPIs (MTTD, MTTF, Defect Escape Rate).
- **`GET /api/v1/repos/:owner/:repo/tech-debt`**
  - Returns amortization schedule, ROI analysis, and repayment items.
- **`GET /api/v1/repos/:owner/:repo/architecture/drift`**
  - Structural violation history and intent drift markers.

### 6. Settings & Admin
- **`GET /api/v1/settings/integrations`**
  - List and manage Slack, Jira, Linear, and monitoring tool (Sentry/Datadog) connections.
- **`GET /api/v1/settings/members`**
  - Manage RBAC, invitations, and Member DNA profiles.
- **`GET /api/v1/settings/billing`**
  - Fetch subscription status, usage metrics, and billing history.
- **`POST /api/v1/settings/sso/mappings`**
  - Configure IDP group to RBAC role mappings.
- **`GET /api/v1/audit-log`**
  - Query platform logs with filters for actor, action, and timestamp.

### 7. External Signals API
- **`POST /api/v1/signals/ingest`**
  - Ingest production incidents or observability alerts into the learning loop.
  - Body: `ExternalSignal` (omitting id/timestamp).

---

## 🧪 Validation Strategy
- **Backend**: All request bodies and response payloads are validated using **Zod** schemas in NestJS interceptors.
- **Frontend**: **TanStack Query** hooks are typed using the shared `interface` definitions to ensure end-to-end safety.
