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

* **Frontend**: React v18.3.1 (Single-Page Application powered by Vite v5.4.0 & Tailwind CSS v3.4.9)
* **Backend**: Python v3.11.9, FastAPI v0.110.3 (async web server), and SQLAlchemy v2.0.49 ORM
* **Database**: PostgreSQL v16.13 (relational database storage managed via Alembic v1.13.1 migrations)
* **Identity**: AWS Cognito User Pools (managed locally via Floci mock AWS identity provider)
* **Infrastructure**: AWS Cloud services provisioned via AWS Cloud Development Kit (CDK v2.254.0)