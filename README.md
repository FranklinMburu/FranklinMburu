# Franklin Mburu Kamande

**Software Engineer — Python Backend** · Engineering Secure Backend Systems | Multi-Tenant SaaS APIs | AI-Powered Execution & Decision Infrastructure

Nairobi, Kenya (UTC+3) · Open to international remote roles (EOR) and B2B contracts

I design, build and maintain production backend systems in Python: multi-tenant APIs, payment and support integrations, background processing and caching, with tests for permissions and failure cases. Over four years of professional experience; currently a Python Developer at Cloudoon (Truehost), a cloud-hosting and website-builder company.

---

## What I Build

- **Secure Backend Systems**: Django/FastAPI applications with JWT authentication, RBAC, audit logging, and transactional integrity patterns
- **Enterprise Architecture**: Multi-tenant systems with tenant isolation strategies, normalized schemas, structured logging, and performance-conscious design
- **Reliable Integrations**: payment (M-Pesa), support (SupportPal) and billing (WHMCS) integrations with versioned caching, Celery background tasks, idempotency keys and retries
- **AI Execution Infrastructure**: Modular pipelines combining LangChain, vector memory (ChromaDB), and deterministic validation layers for controlled, auditable AI-powered decisions
- **Database Systems**: PostgreSQL and MySQL design for consistency, indexing strategies, and complex query optimization

---

## Experience

**Python Developer — Cloudoon (Truehost)** · Nairobi · Nov 2026 – present
- Designed and shipped the customer support-ticket API for the Truehost site builder (Django/DRF, PostgreSQL, SupportPal) with server-side ownership checks and rate limits; about 20,000 ticket requests a month.
- Built the customer-facing My Tickets pages in React; cut p95 latency on ticket and billing endpoints from 1.4 s to 320 ms with versioned, per-customer caching.
- Moved slow upstream calls into Celery tasks with idempotency keys and back-off: failures on upstream timeouts fell from 3.8% to 0.4%.
- Wrote over 1,000 integration tests for ownership, permissions and upstream failures, now required in CI.

**Software Engineer — United Legal Group** · Remote, California, USA · Oct 2025 – 2026
- DRF APIs on PostgreSQL for a production multi-tenant legal-services CRM used by about 1,000 client firms; tenant isolation with JWT, queryset scoping and RBAC.
- Removed N+1 queries on the busiest endpoints: median response 2.1 s → 280 ms (EXPLAIN ANALYZE).

**Senior Head of ICT (Software & Systems) — Stafford Schools** · Nairobi · Oct 2022 – 2025
- M-Pesa STK Push payments with callback verification and automated reconciliation for about 9,000 fee payments a term; month-end reconciliation from five days to four hours.

---

## Core Stack

**Backend & API**
- Python: Django, Django REST Framework, FastAPI, Flask
- PostgreSQL, MySQL, Redis, Celery

**Security & Infrastructure**
- Authentication: JWT, session management
- Authorization: RBAC, permission decorators, policy-based access control, multi-tenant isolation
- Enterprise Patterns: audit logging, structured logging, transactional workflows
- Delivery: Docker, Kubernetes, GitHub Actions, AWS (ECS, RDS), Sentry

**Testing**
- pytest, integration tests for ownership, permissions and failure cases, CI gates

**AI & Memory**
- LangChain, ChromaDB
- RAG pipelines, vector memory systems
- Guardrails and deterministic validation

**Frontend**
- React, TypeScript
- Vue/Vuetify (as needed)

---

## Featured Work

**1. Hostwatch — Multi-tenant Uptime and Incident Service**
- Django, DRF, PostgreSQL, Redis and Celery; deployed on AWS (ECS, RDS) with CI/CD and Sentry
- Tenant isolation enforced in the data layer, with tenant-isolation tests; scheduled checks with retries
- Load-tested with k6 at 400 requests/s for 10 minutes, p95 under 150 ms on 2 vCPU / 4 GB

**2. Nairobi Urban Flood Catastrophe Model — Kenya Re AI4Insurance Hackathon 2026 (Team Lead)**
- Auditable catastrophe-loss engine: hazard → exposure → vulnerability → financial loss → portfolio risk → human decision
- FastAPI backend for a 600-building portfolio across four scenarios; 11 input validation rules stop a run instead of silently correcting data; pytest in CI

Code: [github.com/FranklinMburu/Nairobi-flood-cat-model](https://github.com/FranklinMburu/Nairobi-flood-cat-model) · [Live demo](https://nairobi-flood-cat-model.vercel.app/) · [Case study](https://franklins-portfolio-v1.vercel.app/projects/nairobi-flood-cat-model)

**3. Mini Agentic AI**
- Multi-agent orchestrator coordinating Planner, Coder and Reviewer roles (FastAPI, WebSockets, Gemini)
- Real-time event streaming, schema validation of agent outputs, state snapshots and sandboxed file operations; 66 automated tests

Code: [github.com/FranklinMburu/mini-agentic-ai](https://github.com/FranklinMburu/mini-agentic-ai) · [Case study](https://franklins-portfolio-v1.vercel.app/projects/mini-agentic-ai)

**4. Autonomous Content Studio**
- Turns a topic into a finished, fact-checked, animated YouTube Short using only free tools: script (Gemini) → fact check against sources → narration → animation → captions → video plus a review report
- Runs end to end on GitHub Actions; pipeline, studio and test suites in one repository; 700+ commits

Code: [github.com/FranklinMburu/Autonomous-content-studio](https://github.com/FranklinMburu/Autonomous-content-studio)

**5. ailayer — Shared LLM Gateway**
- Dependency-free Python gateway over four LLM providers with automatic fallback and JSON-output validation
- Blind evaluation on 120 prompts scored by three reviewers drives model choice

[Case study](https://franklins-portfolio-v1.vercel.app/projects/ailayer)

**6. XAUUSD Crossover Research Engine**
- Reproducible event-study pipeline: data ingest and quality validation, event detection, outcome analysis and out-of-sample checks, with pinned dependencies and pytest
- Reports an honest result: on 47 trading days of real data, no demonstrated edge

Code: [github.com/FranklinMburu/xauusd-crossover-research](https://github.com/FranklinMburu/xauusd-crossover-research)

---

## Additional Projects

**Cloudoon Checkout**
- Hosting product selection and checkout: Django 5 + DRF + PostgreSQL API, React 19 + TypeScript front end
- Stripe (test mode), Google and GitHub OAuth; about 830 tests in CI

Code: [github.com/FranklinMburu/cloudoon-checkout](https://github.com/FranklinMburu/cloudoon-checkout)

**Job App OS (Vision 2060)**
- AI job-application assistant (React, TypeScript, Gemini, Firebase) that drafts applications from verified profile facts only, leaving gaps visible instead of inventing qualifications

Code: [github.com/FranklinMburu/job-app-OS](https://github.com/FranklinMburu/job-app-OS) · [Live](https://job-app-os-kappa.vercel.app/)

**Multi-Layer Trading Execution Engine**
- Modular architecture: signal ingestion → validation → execution → monitoring
- Deterministic rule-based validation with risk constraints and guardrails
- Structured event logging for auditability and compliance
- Performance-optimized for latency-sensitive workloads

Private repository — architecture walkthrough available on request

**Supplier Inventory Management System**
- Flask backend with React frontend, PostgreSQL backbone
- JWT-based authentication with RBAC role decorators
- Comprehensive audit logging for inventory transactions
- Normalized schema design with integrity constraints

Private repository — architecture walkthrough available on request

**AI Reasoning & Memory Pipeline**
- FastAPI service with LangChain orchestration and ChromaDB vector storage
- RAG-powered retrieval with modular reasoning and response layers
- Controlled execution with validation guardrails
- Structured logging for observability and debugging

Private repository — architecture walkthrough available on request

---

## How I Work

- Authorization is enforced on the server, at the data-access layer.
- Every feature ships with tests for permissions and failure cases.
- Measure before and after a change; write the decision down.

---

## Current Focus

- Advancing multi-tenant isolation patterns and tenant-aware query design for scalable SaaS systems
- Reliable integrations: caching with explicit invalidation, idempotent background jobs and retries
- Building deterministic validation frameworks for AI-powered execution systems
- Optimizing PostgreSQL schema design and query performance for complex operational workflows

---

## Recognition

- Build54 Build Zero — Runner-up, Team DealShield; selected for venture funding
- Kenya AI Challenge — Finalist, Mercy Corps AgriFin Track, Team ExportPath AI
- Kenya Re AI4Insurance Hackathon 2026 — Team Lead

---

## Connect

- **Portfolio**: https://franklins-portfolio-v1.vercel.app/
- **LinkedIn**: https://www.linkedin.com/in/franklin-mburu/
- **GitHub**: https://github.com/FranklinMburu
- **Email**: franklinmburu05@gmail.com
- **CV**: https://franklins-portfolio-v1.vercel.app/assets/Franklin_Mburu_Kamande_CV.pdf
