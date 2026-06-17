# Welcome to the Axiora Pulse Engineering Wiki

Welcome to the Axiora Pulse engineering documentation repository. This handbook contains production-grade documentation detailing our application architecture, local development workflows, release processes, and troubleshooting runs.

---

## 📖 Wiki Table of Contents

* **[1. Home / System Index](Home)**
  An overview of the Axiora Pulse platform, target audience, core services, and central technology stack.
* **[2. Architecture Deep Dive](Architecture-Deep-Dive)**
  Component system designs, data model definitions, database mappings, and third-party API integration layers (Cognito, Razorpay, SES, Gemini).
* **[3. Local Development Guide](Local-Development-Guide)**
  Docker-compose service layout, orchestrator script usage, mock AWS SSM parameters (via Floci), database seeding, and migrations.
* **[4. CI/CD & Deployment Pipelines](CI-CD-Deployment-Pipelines)**
  PR validations, Ruff checks, automated pytest coverage gating (81%), diff-cover constraints, and staging/production build flows.
* **[5. Developer Onboarding Handbook](Developer-Onboarding-Handbook)**
  Setup checklist, local pre-commit hooks, branch strategies (`develop`, `feature/*`, `release/*`, `main`), and PR best practices.
* **[6. Troubleshooting & Runbooks](Troubleshooting-and-Runbooks)**
  Operations runbooks for database discrepancies, local port conflicts, Cognito clock skews, and Docker Hub timeouts.
* **[7. Gap Analysis & Roadmap](Gap-Analysis-and-Roadmap)**
  A checklist of missing docs, ownership assignments, onboarding suggestions, operational readiness audits, and our release roadmap.

---

## 🚀 Core Tech Stack

Axiora Pulse relies on the following core technology stack:

| Layer | Technology | Version | Purpose & Details |
| :--- | :--- | :--- | :--- |
| 🎨 **Frontend** | React | `v18.3.1` | Single-page UI styled with Tailwind CSS `v3.4.9` & bundled via Vite `v5.4.0` |
| ⚙️ **Backend** | Python & FastAPI | `v3.11.9` / `v0.110.3` | Async REST API services running SQLAlchemy `v2.0.49` ORM |
| 💾 **Database** | PostgreSQL | `v16.13` | Relational transaction store managed via Alembic `v1.13.1` migrations |
| 🔑 **Identity** | AWS Cognito | *Managed* | Secures user authentication (mocked locally using Floci server) |
| ☁️ **Infrastructure** | AWS CDK | `v2.254.0` | Provisions cloud network, ALB, and ECS Fargate services |