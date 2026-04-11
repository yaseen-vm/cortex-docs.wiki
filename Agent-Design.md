# Agent Design

This document defines all AI agents in the Cortex platform — their roles, tools, inputs/outputs, orchestration graphs, and which framework governs each. Read alongside `Architecture.md` for the full picture.

---

## 1. Orchestration Stack

Cortex uses a **layered orchestration model**. Each layer has a distinct job:

| Layer | Framework | Responsibility |
|-------|-----------|---------------|
| **Pipeline orchestration** | LangGraph (Python) | State machine graphs — parallel execution, sequential sub-graphs, checkpointing, human-in-the-loop interrupts, conditional branching |
| **Role-based agent teams** | CrewAI | Declarative agent identity — role, goal, backstory, tools. Agent instances used as nodes within LangGraph graphs. |
| **Foundation** | LangChain | Unified LLM interface (Anthropic/OpenAI/Google), Qdrant/Neo4j integrations, PromptTemplates, structured output parsers, `CortexAuditCallback` |
| **Conversational refinement** | AutoGen (Microsoft) | Multi-agent `GroupChat` for iterative, open-ended refinement tasks not well-suited to rigid graphs |
| **Code execution** | Execa + sandboxed containers | Running tests, linters, Git operations — always in isolated environments |

All orchestration runs in `cortex-agent-runner` (Python). `cortex-service` (NestJS) triggers runs via BullMQ and receives results through job completion events.

---

## 2. Analysis Agent Crew

### 2.1 LangGraph: Analysis Pipeline Graph

```
State: { repoId, diff, commitHash, cmgSnapshot, semanticContext, detections[], issues[] }

ENTRY
  [ingestDiff] → [parseAST] → [updateSemanticIndex] → [updateCMG] → [assembleContext]
                                                                            ↓
         ┌──────────┬────────────────┬────────────┬──────────┬──────────┐
         [historian] [archaeologist]  [architect]  [sentinel] [profiler]   ← parallel fan-out
         └──────────┴────────────────┴────────────┴──────────┴──────────┘
                                          ↓
                                  [issueSynthesizer]
                                          ↓
                                  [scoreAndFilter]
                                          ↓
                                  [createGitHubIssues]
                                         END
```

Each analyst agent node calls its CrewAI `Agent.run(task)` and appends the resulting `Detection[]` to `state.detections`. The LangGraph state is typed; agents cannot mutate each other's detections.

### 2.2 CrewAI Crew: Analysis Agent Crew

**Process:** `hierarchical` — Issue Synthesizer acts as the manager agent; the five analysts are workers it can delegate re-analysis tasks to.

---

#### Historian

| Attribute | Value |
|-----------|-------|
| **Role** | Codebase Historian |
| **Goal** | Detect temporal drift patterns in the codebase and predict their future trajectory |
| **Backstory** | You have memorized the full commit history and can identify when change velocity, coupling patterns, or error rates begin to diverge from their historical norms. You think in trends, not snapshots. |
| **Tools** | `CMGQueryTool`, `GitLogTool`, `ChangeFrequencyTool`, `TrendProjectionTool` |
| **Output shape** | `Detection[]` with `type`, `affectedFiles`, `trendDirection`, `recurrenceProbability`, `evidence` |

**Focus:** Change frequency spikes, entropy increases, coupling regressions, files with accelerating defect rates.

---

#### Archaeologist

| Attribute | Value |
|-----------|-------|
| **Role** | Root Cause Archaeologist |
| **Goal** | Trace every newly introduced pattern or anomaly back to its originating commit and the decision that caused it |
| **Backstory** | You dig through git blame, PR history, and ADR records to find the exact moment a problem was introduced. You never accept surface-level explanations — you find the root. |
| **Tools** | `GitBlameTool`, `PRHistoryTool`, `CMGQueryTool`, `SemanticSearchTool`, `ADRReaderTool` |
| **Output shape** | `Detection[]` each with a `causalChain: CausalNode[]` tracing origin → current manifestation |

**Focus:** Identifying the originating commit and decision for any anomaly found by other agents. Runs in parallel with others but cross-references their detections.

---

#### Architect

| Attribute | Value |
|-----------|-------|
| **Role** | Structural Architect |
| **Goal** | Detect violations against the repository's intended architectural structure, layer boundaries, and ADR decisions |
| **Backstory** | You hold the intended architecture in your mind and can immediately see when reality has drifted from it. You understand dependency inversion, layer isolation, and the cost of architectural debt compounding over time. |
| **Tools** | `CMGQueryTool`, `ADRReaderTool`, `DependencyGraphTool`, `SemanticSearchTool`, `LayerViolationTool` |
| **Output shape** | `Detection[]` with `intentedBehavior`, `actualBehavior`, `violationType` (CIRCULAR_DEP, LAYER_BREACH, PATTERN_DRIFT) |

**Focus:** Circular dependencies, layer boundary violations, divergence from ADRs, architectural pattern drift.

---

#### Sentinel

| Attribute | Value |
|-----------|-------|
| **Role** | Security Sentinel |
| **Goal** | Identify security vulnerabilities, exposed attack surfaces, and dependency risks in the changed code |
| **Backstory** | You think like an attacker. Every new function is a potential injection point, every new dependency a potential supply chain risk. You cross-reference CVE databases and know OWASP top 10 by heart. |
| **Tools** | `CVEFeedTool`, `DependencyGraphTool`, `SemanticSearchTool`, `SecretScanTool`, `OWASPPatternTool` |
| **Output shape** | `Detection[]` with `cveId?`, `owasp?`, `attackVector`, `affectedDependencies[]`, `severity: CRITICAL\|HIGH\|MEDIUM\|LOW` |

**Focus:** Injection vulnerabilities, insecure deserialization, exposed secrets, dependency CVEs, broken access control.

---

#### Profiler

| Attribute | Value |
|-----------|-------|
| **Role** | Performance Profiler |
| **Goal** | Detect performance bottlenecks, N+1 query patterns, memory leaks, and algorithmic complexity regressions introduced in the diff |
| **Backstory** | You see code the way a CPU sees it — you notice when O(n²) sneaks in disguised as a loop, when a database query hides in a hot path, when a closure keeps a reference alive forever. |
| **Tools** | `ASTQueryTool`, `SemanticSearchTool`, `CMGQueryTool`, `ComplexityAnalyzerTool`, `QueryPatternTool` |
| **Output shape** | `Detection[]` with `complexityDelta`, `hotPath`, `estimatedImpact`, `affectedEndpoints[]` |

**Focus:** N+1 queries, unbounded loops, synchronous I/O in async contexts, memory retention patterns, algorithmic regression.

---

### 2.3 Issue Synthesizer

The Issue Synthesizer is the **manager agent** in the CrewAI hierarchical crew. It operates in two modes, selectable per repo:

#### Standard Mode (default)
A single LangChain chain that:
1. Receives all `Detection[]` from all 5 agents
2. Semantically deduplicates using Qdrant similarity search against the open issue database (prevents creating duplicates of existing issues)
3. Scores each unique issue on the 5-dimension matrix: severity, blast radius, trend direction, recurrence probability, fix complexity (FR-203)
4. Filters issues below the configured minimum threshold
5. Returns `Issue[]` in the structured API contract format

#### Debate Mode (AutoGen — optional, reduces false positives)
When 2+ agents produce conflicting findings about the same code location, Debate Mode is triggered. An AutoGen `GroupChat` runs a brief arbitration round:
- Each conflicting agent's findings are represented as messages by an `AssistantAgent`
- Agents can challenge each other's evidence ("this pattern was intentional per ADR-003 and commit abc123")
- A `SynthesizerManager` (GroupChatManager) drives to resolution
- **Termination:** All agents agree on `ISSUE`, `FALSE_POSITIVE`, or `NEEDS_HUMAN` for the disputed finding

**Trade-off:** Debate Mode adds ~2–3 minutes of latency but measurably reduces false positive rate. Recommended when false positive rate targets are not being met.

---

## 3. Fix Agent Crew

### 3.1 LangGraph: Fix Tournament Graph

See `Architecture.md §4` for the full graph definition. Key structural points:

- Fix agents run in **parallel fan-out** — all strategies are attempted simultaneously
- Each candidate goes through a **sequential validation sub-graph** in an ephemeral sandboxed container
- LangGraph **conditional edges** discard failing candidates without stopping the others
- The graph **pauses** (LangGraph `interrupt()`) after PR creation, awaiting the human PR outcome webhook
- On PR rejection, the graph re-enters through the **AutoGen Fix Refinement Loop**

### 3.2 CrewAI Crew: Fix Agent Crew

**Process:** `sequential` per strategy (each agent independently completes its fix task). All strategies run in parallel at the LangGraph level.

---

#### ConservativeFixer

| Attribute | Value |
|-----------|-------|
| **Role** | Minimal Change Specialist |
| **Goal** | Produce the smallest possible correct fix that resolves the issue, touching no code unrelated to the problem |
| **Backstory** | You believe in surgical precision. The best fix is the one that changes the least while still making the problem impossible. You resist the temptation to clean up surrounding code. |
| **Tools** | `SemanticSearchTool`, `ASTQueryTool`, `GitDiffTool`, `SandboxRunnerTool` |
| **Constraint** | Diff must be ≤ 50 lines changed |

---

#### RefactorFixer

| Attribute | Value |
|-----------|-------|
| **Role** | Clean Code Architect |
| **Goal** | Produce the cleanest long-term solution, improving code quality and maintainability in the affected area |
| **Backstory** | You see the fix as an opportunity to leave the code better than you found it. You refactor with purpose — not arbitrarily, but to eliminate the conditions that made this issue possible. |
| **Tools** | `SemanticSearchTool`, `ASTQueryTool`, `CMGQueryTool`, `SandboxRunnerTool` |
| **Constraint** | Must not introduce new external dependencies (SC-08) |

---

#### DefensiveFixer

| Attribute | Value |
|-----------|-------|
| **Role** | Defensive Programming Expert |
| **Goal** | Resolve the issue by adding validation, guards, error handling, and fallbacks to make the failure mode impossible |
| **Backstory** | You assume everything will go wrong and code accordingly. Your fixes survive hostile inputs, network failures, and unexpected state. You never leave a code path without a safe exit. |
| **Tools** | `SemanticSearchTool`, `ASTQueryTool`, `TestGeneratorTool`, `SandboxRunnerTool` |
| **Constraint** | Must add tests covering the new defensive code paths |

---

#### PerformanceFixer *(optional — Strategy D)*

| Attribute | Value |
|-----------|-------|
| **Role** | Performance Optimization Specialist |
| **Goal** | Resolve the issue while improving or maintaining all performance characteristics of the affected code path |
| **Backstory** | You fix bugs without making anything slower. You profile before and after, and you know the cost of every abstraction. |
| **Tools** | `SemanticSearchTool`, `ASTQueryTool`, `ComplexityAnalyzerTool`, `BenchmarkTool`, `SandboxRunnerTool` |
| **Constraint** | Must include complexity analysis commentary in the PR description |

---

#### SecurityFixer *(optional — Strategy E)*

| Attribute | Value |
|-----------|-------|
| **Role** | Security Hardening Engineer |
| **Goal** | Resolve the issue with maximum security posture, following OWASP guidelines and defence-in-depth principles |
| **Backstory** | You think about every fix in terms of attack surface reduction. You don't just fix the bug — you harden the surrounding code against the class of vulnerability it represents. |
| **Tools** | `SemanticSearchTool`, `ASTQueryTool`, `OWASPPatternTool`, `SecretScanTool`, `SandboxRunnerTool` |
| **Constraint** | Must not weaken any existing security controls |

---

### 3.3 Meta-Judge

A single LangChain chain (not a CrewAI agent). Receives all passing fix candidates + their validation results and selects the winner using a weighted scoring formula:

| Criterion | Weight | Source |
|-----------|--------|--------|
| Test suite performance (pass rate + coverage delta) | 30% | Validation sub-graph results |
| Code quality delta (lint score before vs. after) | 20% | `lintCheck` node output |
| CMG health trajectory (Neo4j health score projection) | 25% | `blastRadiusCheck` + CMG query |
| Reviewer DNA alignment (predicted approval likelihood) | 25% | Reviewer Simulator output |

The Meta-Judge also produces the `metaJudgeRationale` string that appears in the PR description (FR-402).

### 3.4 Reviewer Simulator

A LangChain chain built **dynamically per run** from the target reviewer's DNA profile fetched from PostgreSQL.

**Inputs:** Fix candidate diff + reviewer's `ReviewerDNA` object (approval rate, preferred style, expertise domains, historical concerns)

**Outputs:**
- `approvalLikelihood: number` (0–100)
- `predictedConcerns: string[]` (top 3 likely review comments)

Used by both the Meta-Judge (to weight the final selection) and included in the PR description (FR-402).

---

## 4. AutoGen Conversation Patterns

### 4.1 Fix Refinement Loop (FR-407)

Triggered when a Cortex PR is closed without merging. Runs as an AutoGen `GroupChat` for up to **3 revision cycles** before escalating to human.

**Agents in the conversation:**

| Agent | Type | Role |
|-------|------|------|
| `FixAgent` | AssistantAgent | Generates revised fix incorporating reviewer feedback |
| `ReviewerSimulatorAgent` | AssistantAgent | Simulates reviewer concerns based on the DNA model and rejection comments |
| `CodeValidatorAgent` | AssistantAgent | Checks revised fix against the validation pipeline |
| `OrchestratorProxy` | UserProxyAgent | Terminates conversation when a valid fix is reached or max iterations hit |

**Conversation flow:**
```
OrchestratorProxy: "PR was rejected. Here are the reviewer comments: [...]
                    Here is the original fix: [diff]
                    FixAgent, propose a revision."

FixAgent:          "Given the concerns about test coverage, I'll revise to add
                    tests for edge cases X and Y. Here's my revised diff: [...]"

ReviewerSimulator: "The reviewer also cares about naming consistency per their
                    history. The variable `tmp` on line 42 will likely be flagged."

FixAgent:          "Revised: [updated diff with renamed variable]"

CodeValidator:     "Validation results: tests pass, lint clean, blast radius
                    unchanged. This candidate is eligible."

OrchestratorProxy: [terminates — valid fix found]
```

**Termination conditions:**
1. `CodeValidatorAgent` confirms a passing fix → re-enter Fix Tournament graph at `[metaJudge]`
2. Max 5 conversation rounds reached → proceed to `[humanEscalation]`

### 4.2 Issue Synthesizer Debate (FR-202 — optional)

Triggered when 2+ analysis agents produce conflicting findings on the same code location.

**Agents:**
- One `AssistantAgent` per conflicting analysis agent (e.g., `HistorianDebateAgent`, `ArchaeologistDebateAgent`)
- `SynthesizerManager` (`GroupChatManager`): custom speaker selection function drives agents to take turns presenting and challenging evidence

**Termination:** All agents agree on `ISSUE`, `FALSE_POSITIVE`, or `NEEDS_HUMAN` for the disputed location.

**When to enable:** When false positive rate targets are not met (> 15% MVP, > 8% V1). The ~2–3 min latency cost is worth the accuracy gain at scale.

---

## 5. Context Assembly (LangChain — AR-02)

All analysis and fix agents receive context assembled by a shared `ContextAssembler` LangChain chain. Context assembly is **deterministic and reproducible** (logged per run for audit).

### Assembly Steps

1. **Semantic search** → Qdrant top-k query using the diff as the query vector → returns most semantically relevant code entities (functions, classes, modules) from the full repository
2. **CMG traversal** → Neo4j query returning the dependency graph slice for all files in the diff (1-hop neighbourhood)
3. **Issue history** → PostgreSQL query for recent closed issues affecting the same modules
4. **Compression** → LangChain `ContextualCompressionRetriever` trims assembled context to fit within the model's context window while preserving the highest-relevance chunks
5. **Assembly** → Structured prompt context block: diff + relevant code entities + dependency graph slice + recent issue history

### Context Budget (AR-05)

Each agent operates within a configurable token budget. If the assembled context exceeds the budget, `ContextAssembler` downscopes by: reducing k in the Qdrant search → reducing CMG traversal depth → removing lower-relevance historical issues. The run never fails from context overflow — it degrades gracefully.

---

## 6. Agent Decision Logging (LangChain Callbacks — AR-03)

All LLM calls across all agents use a shared `CortexAuditCallback` (LangChain `BaseCallbackHandler`). It fires on:

- `on_llm_start`: logs `runId`, `analysisRunId`, `agentRole`, `model`, `promptTokens`, constructed prompt
- `on_llm_end`: logs `completionTokens`, `latencyMs`, full response text
- `on_tool_start` / `on_tool_end`: logs all tool calls and their outputs
- `on_chain_error`: logs any exception with full stack trace

Every log entry is written to the PostgreSQL `AgentDecision` table. Retained 90 days (DR-01). Accessible via the `/api/v1/audit-log` endpoint.

---

## 7. Tool Library

Standard tools available across agent crews. All tools are LangChain `BaseTool` subclasses registered on the relevant CrewAI agents.

| Tool | Description | Used By |
|------|-------------|---------|
| `CMGQueryTool` | Cypher query against the Neo4j CMG | All analysts, Meta-Judge |
| `SemanticSearchTool` | k-NN vector search in Qdrant | All analysts, all fixers, context assembly |
| `GitLogTool` | Read git log, blame, and diff history | Historian, Archaeologist |
| `ASTQueryTool` | Tree-sitter AST query on changed files | Architect, Profiler, all fixers |
| `ADRReaderTool` | Read and index Architecture Decision Records | Archaeologist, Architect |
| `PRHistoryTool` | Query historical PR comments and reviews | Archaeologist, Reviewer Simulator |
| `DependencyGraphTool` | Resolve package dependency trees | Sentinel, Architect |
| `CVEFeedTool` | Query NVD/OSV for CVE advisories | Sentinel |
| `OWASPPatternTool` | Match code patterns against OWASP top 10 | Sentinel, SecurityFixer |
| `ComplexityAnalyzerTool` | Compute cyclomatic/algorithmic complexity | Profiler, PerformanceFixer |
| `GitDiffTool` | Generate diffs from fix candidates | All fixers |
| `SandboxRunnerTool` | Execute commands in sandboxed container | All fixers (test runs, lint) |
| `TestGeneratorTool` | Generate test stubs for new code paths | DefensiveFixer |
| `BenchmarkTool` | Run micro-benchmarks before/after fix | PerformanceFixer |
| `SecretScanTool` | Run Gitleaks on generated diffs | Sentinel, SecurityFixer, validation |
| `ChangeFrequencyTool` | Compute per-file/function change rates | Historian |
| `TrendProjectionTool` | Project future health score from trend data | Historian, Meta-Judge |
| `LayerViolationTool` | Detect architectural layer boundary breaches | Architect |
| `QueryPatternTool` | Detect ORM/DB query anti-patterns (N+1) | Profiler |

---

## 8. Sandbox Isolation (SC-03)

Fix agents execute all code (test runs, linters, Git operations) inside **ephemeral containers**:

- Spun up per fix candidate, torn down automatically on completion
- **No external network access** — tests run against the repo clone only
- **No access to other clients' code** — volume-mounted: read-only repo clone + write-only results directory
- Language-specific base images: `node:20`, `python:3.12`, `golang:1.22`, `eclipse-temurin:21`, etc.
- Orchestrated by `cortex-agent-runner` via Docker SDK (self-hosted) or Kubernetes `Job` objects (K8s deployment)
- **Teardown guaranteed** even on agent crash — containers registered with a watchdog that force-kills after `maxRuntime` (default: 10 min)

---

## 9. Model Configuration (AR-01)

Default model assignments, configurable per agent type via `.cortex.yml` or the settings dashboard:

| Agent Group | Default Model | Rationale |
|------------|--------------|-----------|
| Analysis agents (all 5) | `claude-sonnet-4-6` | Speed-cost balance for parallel runs |
| Issue Synthesizer | `claude-sonnet-4-6` | Structured deduplication and scoring |
| Fix agents (all strategies) | `claude-opus-4-6` | Best-in-class fix quality for code generation |
| Meta-Judge | `claude-opus-4-6` | Complex multi-criteria reasoning |
| Reviewer Simulator | `claude-sonnet-4-6` | Prediction task, lower complexity |
| AutoGen refinement agents | `claude-sonnet-4-6` | Conversational speed matters here |

Alternative providers (`gpt-4o`, `gemini-1.5-pro`) can be selected per agent type via the LangChain unified interface with no code changes in the agent logic.
