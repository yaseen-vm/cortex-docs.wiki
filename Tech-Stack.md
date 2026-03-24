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
* **CLI Orchestration:** **Execa** (Secure, promise-based process execution)
* **AI Agents:**
    * **Claude Code CLI** (Anthropic)
    * **Gemini CLI** (Google)
    * **OpenAI Codex CLI** (OpenAI)
* **Code Intelligence:** **Tree-sitter** (AST parsing for high-precision code context)
* **Agent Logic:** Custom NestJS Services (Multi-agent tournament orchestration)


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

