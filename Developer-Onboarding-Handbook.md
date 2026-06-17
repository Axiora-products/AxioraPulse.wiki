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

Our team uses a structured branching strategy to maintain stability in release channels:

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
    branch release/v1.0.0
    checkout release/v1.0.0
    commit id: "Hardening / Fix minor bug"
    checkout develop
    merge release/v1.0.0 id: "Sync release back to dev"
    checkout main
    merge release/v1.0.0 id: "Deploy Prod" tag: "v1.0.0"
```

* **`develop`**: The primary integration branch. All active development is merged here first.
* **`feature/*`**: Short-lived branches created from `develop`. They must target `develop` in pull requests.
* **`release/vX.Y.Z`**: Cut from `develop` when staging a release. Triggers deployment to the AWS QA/Staging environment.
* **`main`**: Reflects production. Merged from a release branch once approved. Triggers production deployment.
* **`hotfix/*`**: Cut directly from `main` to address critical production issues, merged back to both `main` and `develop`.

---

## 💡 Git Best Practices

* **Sync Regularly**: Pull `develop` daily to avoid merge conflicts:
  ```bash
  git checkout develop && git pull origin develop
  git checkout feature/my-feature && git merge develop
  ```
* **Keep Branches Focused**: Keep pull requests focused on a single feature or bugfix. Small, reviewable PRs are merged faster.
* **Run Tests Locally**: Always run `./run-local.sh -t` on your machine before pushing your branch to GitHub.
