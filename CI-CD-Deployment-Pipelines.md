# CI/CD & Deployment Pipelines

Our continuous integration and continuous deployment pipelines are fully automated using GitHub Actions.

---

## 🗺️ CI/CD Pipeline Diagram

```mermaid
graph TD
    Developer[Developer] -->|Push / PR| GitHub[GitHub Repository]
    GitHub -->|Trigger| GHA[GitHub Actions Runner]
    
    subgraph CI_Validation ["CI Validation"]
        GHA --> Ruff[Ruff Check & Format]
        GHA --> Migrate[Run Alembic Migrations]
        GHA --> Pytest[Run Pytest with Coverage]
        Pytest --> Diff[Diff-Cover Gating >= 80%]
    end

    subgraph CD_Staging ["CD Staging (Future State)"]
        Diff -->|Pass & Merge to release/*| BuildStg[Build Production Docker Image]
        BuildStg -->|Push| ECRStg[AWS ECR Staging]
        ECRStg -->|Trigger Deploy| ECSStg[AWS ECS Staging Cluster]
    end

    subgraph CD_Production ["CD Production (Future State)"]
        ECSStg -->|Approve PR to main| BuildProd[Build Production Docker Image]
        BuildProd -->|Push| ECRProd[AWS ECR Production]
        ECRProd -->|Trigger Deploy| ECSProd[AWS ECS Production Cluster]
    end
```

---

## 🚀 GitHub Actions Workflows

Our workflow pipelines are split into:
* **[pr-validation.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/pr-validation.yml)**: Entrypoint for all pull requests.
* **[develop-validation.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/develop-validation.yml)**: Entrypoint for pushes/merges to the develop, main, and release branches.
* **[reusable/](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/reusable)**: Folder containing modular task templates (`backend-validation.yml`, `frontend-validation.yml`, `cdk-validation.yml`, `docker-build.yml`).

### PR Validation Pipeline (Current State)
* **Trigger**: Triggered on push or pull request to `develop`, `main`, and `release/**` branches.
* **Rationale**: Checks format compliance, lint errors, and database migration integrity before verifying the Pytest suite.
* **Gating**: Checks code coverage using `diff-cover` on pull requests. Any new or modified lines of code in the PR must have a coverage metric of at least **80%** (`--fail-under=80`), otherwise the build fails.

### ECR & Deployment Pipeline (Target State)
* **Build Validation**: Currently, pushes to the develop branch trigger `docker-build-backend` and `docker-build-frontend` to compile the Docker containers and confirm they package without errors. In this pipeline, `push` is set to `false`.
* **Staging/Production Push (Future State)**: Deployments will be triggered when branches matching `release/**` or `main` are updated. At that stage, `push` will be changed to `true`, pushing the built images to AWS ECR and updating ECS task definitions to deploy container updates.
