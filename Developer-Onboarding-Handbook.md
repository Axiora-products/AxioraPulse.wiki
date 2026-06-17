# Developer Onboarding & Git Workflow

Welcome to the team! Follow this handbook to set up your environment and align with our development standards.

---

## 📋 Onboarding Checklist

1. **Clone the Repository**:
   ```bash
   git clone git@github.com:Axiora-products/AxioraPulse.git
   cd AxioraPulse
   ```
2. **Install Local Python virtualenv**:
   Ensure Python 3.11.9 (or newer 3.11.x) is installed, then create a local environment to support IDE completions and hooks:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r backend/requirements.txt pytest ruff alembic
   ```
3. **Configure Pre-Commit Hooks**:
   We use pre-commit to run Ruff checks automatically before every commit:
   ```bash
   pip install pre-commit
   pre-commit install
   ```
4. **Start the Stack**:
   Execute the orchestrator script:
   ```bash
   ./run-local.sh
   ```
5. **Verify Stack is Running**:
   Open [http://localhost:5173](http://localhost:5173) in your browser. Verify you can access the dashboard.

---

## 🌿 Git Branching Strategy

Our team uses a structured branching strategy to maintain stability across development, QA, and production environments:

![Git Branching Strategy](axiorapulse_git_branching.jpg)

[🎨 Open and edit this diagram in Excalidraw](https://excalidraw.com/#json=Gl0DIIhv1iEMhHa2uNL88,QaH4adRtM1xBl0bV_DnWZA) | [📄 Download Excalidraw Source File](axiorapulse_git_branching.excalidraw)

<details>
<summary>💻 View Mermaid Text Source Code</summary>

```mermaid
gitGraph
    commit id: "Initial Commit"
    branch develop
    checkout develop
    commit id: "Feature Setup"
    branch feature/my-feature
    checkout feature/my-feature
    commit id: "Add logic"
    commit id: "Add unit tests"
    checkout develop
    merge feature/my-feature id: "Merge PR"
    branch release/test/v1.0.0
    checkout release/test/v1.0.0
    commit id: "Hardening QA"
    checkout develop
    merge release/test/v1.0.0 id: "Sync back fixes"
    branch release/prod/v1.0.0
    checkout release/prod/v1.0.0
    checkout main
    merge release/prod/v1.0.0 id: "Deploy Prod" tag: "v1.0.0"
```

</details>

* **`develop`**: The primary integration branch. All active development is merged here first.
* **`feature/*`**: Short-lived branches cut from `develop` for individual features or fixes. Pushed as PRs targeting `develop`.
* **`release/test/*`**: Cut from `develop` when staging a release. Triggers automated deployment to the **AWS QA/Staging Environment** via `release-qa.yml`.
* **`release/prod/*`**: Staged release branches cut from `release/test/*` or `develop`. Triggers production deployment via `promote-prod.yml`.
* **`main`**: Reflects stable production code. Updated via merge from `release/prod/*` upon successful production deploy.
* **`hotfix/*`**: Cut directly from `main` to address critical production issues, merged back to both `main` and `develop`.

---

## 📋 Pull Request (PR) Policy & Guidelines

To maintain code quality and ensure a clean release log, follow these requirements when creating a Pull Request:

### 1. Title Convention (Conventional Commits)
All PR titles must follow the conventional commits format: `<type>(<scope>): <short description>`
* `feat(backend)` or `feat(frontend)`: Introduces a new feature.
* `fix(api)` or `fix(ui)`: Repairs a bug.
* `docs(wiki)`: Updates documentation or diagrams.
* `test(backend)`: Adds or updates test coverage.
* `chore(deps)`: Routines, configurations, or dependencies upgrades.

*Example*: `feat(backend): add authentication check to user profiles router`

### 2. PR Description Template
When opening a PR, populate the description with:
* **Context**: What was implemented/fixed and why.
* **How to Verify**: Explicit steps and commands a reviewer can run locally to verify changes.
* **Related Ticket/Issue**: Reference ticket numbers (e.g. `Resolves #42` or `Closes #101`).

### 3. Required Merge Gates (CI Checks)
A PR can only be merged if it meets the following criteria:
* **Linting & Formatting Check**: Passes Ruff formatting and TypeScript build checks.
* **Alembic Validation**: Migrations synthesize and run successfully on the test database.
* **Pytest Gating**: Test suite passes with code coverage gated at **`>= 80%`** (enforced via `diff-cover`).
* **CDK Validation**: CDK template successfully synthesizes (`cdk synth`).
* **Approvals**: Minimum of 1 approved review from a team member.

### 4. Branch Naming Guidelines
Use descriptive, structured branch names to make it easy to identify the purpose of a branch:
* **Feature Branches**: `feature/<issue-number>-<short-description>` or `feature/<short-description>` (e.g. `feature/42-cognito-login` or `feature/add-survey-exporter`)
* **Bugfix Branches**: `bugfix/<issue-number>-<short-description>` or `fix/<short-description>` (e.g. `bugfix/101-migration-lock` or `fix/frontend-routing`)
* **Hotfix Branches**: `hotfix/<issue-number>-<short-description>` (e.g. `hotfix/billing-session-crash`)
* **Release Branches**: `release/test/<version>` (e.g. `release/test/v1.2.0`) or `release/prod/<version>` (e.g. `release/prod/v1.2.0`)

---

## 💡 Git Best Practices

* **Sync Regularly**: Pull `develop` daily to avoid merge conflicts:
  ```bash
  git checkout develop && git pull origin develop
  git checkout feature/my-feature && git merge develop
  ```
* **Keep Branches Focused**: Keep pull requests focused on a single feature or bugfix. Small, reviewable PRs are merged faster.
* **Run Tests Locally**: Always run `./run-local.sh -t` on your machine before pushing your branch to GitHub.
