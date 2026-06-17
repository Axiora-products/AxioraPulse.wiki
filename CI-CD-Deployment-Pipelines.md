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

    subgraph CD_Staging ["CD QA (Implemented State)"]
        Diff -->|Push to release/test/**| BuildStg[Build QA Docker Images]
        BuildStg -->|Push & Cache| ECRStg[AWS ECR QA]
        ECRStg -->|Trigger Deploy| ECSStg[AWS ECS QA Cluster]
    end

    subgraph CD_Production ["CD Production (Implemented State)"]
        ECSStg -->|Push to release/prod/**| PromoteProd[Promote Backend Image & Rebuild Frontend]
        PromoteProd -->|Push| ECRProd[AWS ECR Production]
        ECRProd -->|Trigger Deploy| ECSProd[AWS ECS Production Cluster]
    end
```

---

## 🚀 GitHub Actions Workflows

Our workflow pipelines are split into:
* **[pr-validation.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/pr-validation.yml)**: Entrypoint for all pull requests targeting `develop`, `main`, and `release/**`. Runs Ruff formatting checks, linting, and Alembic migrations validation.
* **[develop-validation.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/develop-validation.yml)**: Validates pushes/merges to the `develop`, `main`, and `release/**` branches.
* **[release-qa.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/release-qa.yml)**: Builds and deploys the QA environment.
* **[promote-prod.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/promote-prod.yml)**: Promotes images and deploys the Production environment.
* **[destroy-qa.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/destroy-qa.yml)**: Manual teardown workflow to destroy the QA infrastructure and release resource allocations.
* **Validation Sub-tasks**: Directly located in `.github/workflows/` (`backend-validation.yml`, `frontend-validation.yml`, `cdk-validation.yml`, `docker-build.yml`).

### 1. PR Validation Pipeline
* **Trigger**: Open pull requests targeting `develop`, `main`, and `release/**`.
* **Rationale**: Checks style compliance, lint errors, and database migration integrity before verifying the Pytest suite.
* **Gating**: Code coverage is verified using `diff-cover`. Any new or modified lines of code in the PR must have a test coverage of at least **80%** (`--fail-under=80`), otherwise the check fails.

### 2. QA Deployment Pipeline (`release-qa.yml`)
* **Trigger**: Push/merge to `release/test/**` branches.
* **Execution**:
  1. Runs backend validation tests and CDK template verification.
  2. Cancels any stuck CloudFormation updates and deploys the QA infrastructure (`<CDK_STACK_QA>`) via CDK.
  3. Checks if images with the current commit SHA already exist in ECR (skips build if they do to save time).
  4. If needed, builds and pushes QA Docker containers (`<ECR_REPO_BACKEND_QA>` and `<ECR_REPO_FRONTEND_QA>`) to ECR using **Docker Buildx layer registry caching** (`cache-from/to: type=registry`) to speed up subsequent runs.
  5. Renders the ECS task definitions (substituting parameters like target environment `qa` and the `DB_SECRET_ARN` from SSM) and deploys them to the `<ECS_SERVICE_BACKEND_QA>` and `<ECS_SERVICE_FRONTEND_QA>` services in the `<ECS_CLUSTER_QA>` Fargate cluster.

### 3. Production Deployment Pipeline (`promote-prod.yml`)
* **Trigger**: Push/merge to `release/prod/**` branches.
* **Execution**:
  1. Authenticates against both QA and Production AWS accounts.
  2. Pulls the verified QA backend Docker image (`<ECR_REPO_BACKEND_QA>`) and promotes it (tags and pushes) to the Production ECR repo (`<ECR_REPO_BACKEND>:prod` and `<ECR_REPO_BACKEND>:sha-${{ github.sha }}`) directly, avoiding rebuild issues.
  3. Rebuilds the React frontend using production-specific SSM parameters (Vite endpoints, client IDs) and pushes the image (`<ECR_REPO_FRONTEND>`) to the Production ECR repo.
  4. Deploys the Production infrastructure (`<CDK_STACK_PROD>`) using the CDK stack (triggered with `CDK_PROD_ENABLED=true`).
  5. Updates ECS task definitions for the `<ECS_SERVICE_BACKEND_PROD>` and `<ECS_SERVICE_FRONTEND_PROD>` services in the `<ECS_CLUSTER_PROD>` Fargate cluster.

