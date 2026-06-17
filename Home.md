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

## 🚀 Tech Stack Overview

Axiora Pulse utilizes a modern, robust, and highly-tested technology stack:

* **Frontend**: React.js with Vite dev server (Hot Module Replacement), Axios client, and Tailwind CSS.
* **Backend**: Python 3.12, FastAPI (high-performance async web framework), Uvicorn ASGI server, and SQLAlchemy 2.0 ORM.
* **Database**: PostgreSQL 16.13 (relational storage with transactional safety) and Alembic (lightweight database migration manager).
* **Identity**: AWS Cognito User Pools (secure sign-in/sign-up and session tokens) and Floci (mock AWS identity provider for local runs).
* **Integrations**: Google Gemini Pro (survey analytics & insights), AWS Simple Email Service (SES) (transactional emails), Razorpay SDK (subscriptions & billing), and Whisper (audio survey transcription).