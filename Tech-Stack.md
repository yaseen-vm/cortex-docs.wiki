# Tech Stack

This document outlines the specific libraries, frameworks, and plugins used across the Cortex platform.

## 1. Backend Core
* **Runtime:** Node.js (LTS v20+)
* **Language:** TypeScript (Strict mode)
* **Framework:** **NestJS** (Modular, dependency injection, high maintainability)
* **VCS Integration:**
    * **GitHub:** `@octokit/rest`
    * **GitLab:** `@gitbeaker/rest`
    * **Bitbucket:** `bitbucket` (Official SDK)
* **Task/Queue Management:** **BullMQ** (High-performance task processing via Redis)
* **Validation:** **Zod** (Type-safe schema validation)
* **Security:** `helmet` (Security headers), `@nestjs/throttler` (Rate limiting)


## 2. Frontend Core
* **Framework:** **Next.js (App Router)** (Scalable, SEO-friendly, and secure)
* **Authentication:** **Auth.js (NextAuth)** (Secure OAuth integration for GitHub, GitLab, and Bitbucket)
* **Data Fetching:** **TanStack Query** (Efficient server state management)
* **Styling:** **Tailwind CSS** (Utility-first, maintainable styling)
* **UI Components:** **Shadcn UI** (Professional-grade, accessible components)
* **Forms:** **React Hook Form** + **Zod** (Type-safe client-side validation)
* **Icons:** **Lucide React**


## 3. Databases & ORMs
* **Primary ORM:** **Prisma** (Type-safe, maintainable schema management)
* **Relational DB:** **PostgreSQL** (Robust, scalable metadata storage)
* **Graph DB:** **Neo4j** (Codebase Memory Graph for dependency mapping)
* **Vector DB:** **Qdrant** (Scalable vector search for code embeddings)
* **Cache/Queue:** **Redis** (High-speed state management for BullMQ)


## 4. AI & Agent Runtime

> All orchestration runs in **`cortex-agent-runner`** — a dedicated Python microservice. `cortex-service` (NestJS) enqueues BullMQ jobs; `cortex-agent-runner` consumes them and writes results back to PostgreSQL.

### 4a. Orchestration Layer (`cortex-agent-runner` — Python)
* **Pipeline Orchestration:** **LangGraph** — State machine graphs for the Analysis Pipeline, Fix Tournament, and all three Learning Loop cycles. Provides parallel fan-out/fan-in, Redis-backed checkpointing (crash recovery), human-in-the-loop `interrupt()`, and conditional branching. Replaces the originally planned custom NestJS orchestration.
* **Foundational AI Toolkit:** **LangChain** — Unified LLM interface (Anthropic, OpenAI, Google), built-in Qdrant and Neo4j vector store integrations, PromptTemplates, structured output parsers, and `CortexAuditCallback` for complete agent decision logging (AR-03).
* **Role-Based Agent Teams:** **CrewAI** — Declarative agent identity (role, goal, backstory, tools) for the **Analysis Agent Crew** (Historian, Archaeologist, Architect, Sentinel, Profiler + Issue Synthesizer as manager) and the **Fix Agent Crew** (ConservativeFixer, RefactorFixer, DefensiveFixer, PerformanceFixer, SecurityFixer).
* **Conversational Refinement:** **AutoGen** (Microsoft) — Multi-agent `GroupChat` for the Fix Refinement Loop (post-PR-rejection, FR-407) and the optional Issue Synthesizer Debate (false positive reduction, FR-202).
* **LLM Providers (via LangChain interface):** `claude-sonnet-4-6` (analysis agents, default), `claude-opus-4-6` (fix generation + meta-judge, default). Switchable per agent type to OpenAI GPT-4o or Google Gemini via LangChain with no agent logic changes (AR-01).

### 4b. Code Intelligence & Execution (`cortex-service` — NestJS)
* **CLI Orchestration:** **Execa** — Secure, promise-based invocation of Git CLI, test runners, and language-specific linters. No shell interpolation.
* **AI Agent CLIs:** **Claude Code CLI**, **Gemini CLI**, **OpenAI Codex CLI** — Invoked inside sandboxed containers for fix generation; agent selection is configurable per run (IR-02).
* **Code Intelligence:** **Tree-sitter** — AST parsing for Python, TypeScript, JavaScript, Go, Java, Ruby (MVP); Rust, C#, Kotlin (V1).
* **Embedding Model:** Code-optimized embedding model (e.g., `voyage-code-2` or `text-embedding-3-large`) for Semantic Index population in Qdrant.


## 5. Testing & Quality
* **Testing Framework:** **Vitest** (Fast, modern unit/integration testing)
* **E2E Testing:** **Playwright** (Scalable cross-browser testing)
* **Security Scanning:** **Gitleaks** (Secret detection) + **Trivy** (Vulnerability scanning)
* **Code Quality:** **ESLint** + **Prettier** (Maintainable linting and formatting)
* **Automation:** **Husky** (Git hooks) + **lint-staged**
* **AI Evaluation:** **Promptfoo** (Testing agent outputs and prompt quality)


## 6. Infrastructure & Deployment
* **Containerization:** **Docker** (Consistent environment across all stages)
* **Orchestration:** **Kubernetes (K8s)** + **Helm** (Highly scalable and maintainable deployment)
* **Infrastructure as Code:** **Terraform** (Secure, declarative infrastructure management)
* **Ingress/Proxy:** **Traefik** (Modern, automated reverse proxy and SSL)
* **CI/CD Integration:** **GitHub Actions**, **GitLab CI**, **Bitbucket Pipelines**
* **Observability:** **OpenTelemetry** (Distributed tracing) + **Winston** (Structured logging)
* **Secrets Management:** **HashiCorp Vault** (Enterprise-grade security for credentials)


## 7. Utilities
* **API Client:** **Axios** (High-level external API integration)
* **Encryption:** **Argon2** (Secure, modern hashing for sensitive data)
* **VCS Parsing:** **git-url-parse** (Securely handling URLs for multiple VCS providers)
* **Date Handling:** **date-fns** (Modular and maintainable date logic)
* **CLI UX:** **Chalk** + **Ora** (Professional terminal output and progress states)
* **Identifiers:** **uuid** (Collision-resistant unique IDs)
* **Configuration:** **dotenv** (Secure environment variable management)

