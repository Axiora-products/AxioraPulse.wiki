# CI/CD & Deployment Pipelines

Our continuous integration and continuous deployment pipelines are fully automated using GitHub Actions.

---

## 🗺️ CI/CD Pipeline Diagram

![CI/CD Pipeline Diagram](axiorapulse_cicd_pipeline.jpg)

[🎨 Open and edit this diagram in Excalidraw](https://excalidraw.com/#json=4oincL5_8tlcowAKfcMg6,K6Z16i7rXQMizDLsZ2vM9w) | [📄 Download Excalidraw Source File](axiorapulse_cicd_pipeline.excalidraw)

<details>
<summary>💻 View Mermaid Text Source Code</summary>

```mermaid
graph TD
    Developer[Developer] -->|Push / PR| GitHub[GitHub Repository]
    GitHub -->|Trigger| GHA[GitHub Actions Runner]
    
    subgraph CI_Validation ["CI Validation (PR Check)"]
        GHA --> Ruff[Ruff Lint & Format]
        GHA --> Migrate[Run Alembic Migrations]
        GHA --> Pytest[Run Pytest with Coverage]
        Pytest --> Diff[Diff-Cover Gating >= 80%]
    end

    subgraph CD_QA ["CD QA (release/test/**)"]
        Diff -->|Pass| BuildQA[Build/Verify QA Images]
        BuildQA -->|Push| ECRQA[AWS ECR QA]
        ECRQA -->|CDK Deploy| CDKQA[Deploy AxioraPulseStackQa]
        CDKQA -->|ECS Deploy| ECSQA[QA ECS Fargate Cluster]
    end

    subgraph CD_Prod ["CD Production (release/prod/**)"]
        ECRQA -->|Promote Backend Image| ECRProd[AWS ECR Production]
        ECRQA -->|Rebuild Frontend (Prod SSM)| ECRProd
        ECRProd -->|CDK Deploy| CDKProd[Deploy AxioraPulseStackProd]
        CDKProd -->|ECS Deploy| ECSProd[Prod ECS Fargate Cluster]
    end
```

</details>

---

## 🚀 GitHub Actions Workflows

We use a modular set of GitHub Actions workflows to validate code, build Docker images, and deploy resources:

| Workflow File | Trigger | Key Actions | Target Environment |
| :--- | :--- | :--- | :--- |
| **[pr-validation.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/pr-validation.yml)** | PR to `develop`/`main`/`release/**` | Ruff lint/format, Alembic migration test, Pytest (gated >= 80% coverage), CDK synth check, Frontend build check | *CI Validation* |
| **[develop-validation.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/develop-validation.yml)** | Push to `develop` | Validation check, builds Frontend & Backend Docker images, pushes to QA ECR | **AWS ECR QA** |
| **[release-qa.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/release-qa.yml)** | Push to `release/test/**` | Deploys QA CDK infrastructure, checks/builds missing Docker images, deploys tasks to QA ECS, runs smoke tests | **AWS QA Cluster** |
| **[promote-prod.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/promote-prod.yml)** | Push to `release/prod/**` | Pulls QA backend image, tags & pushes to Prod ECR, rebuilds Frontend with Prod SSM variables, deploys Prod CDK, deploys to Prod ECS | **AWS Production Cluster** |
| **[destroy-qa.yml](file:///Users/roopsaisurampudi/projects/axiora/axiorapulse/.github/workflows/destroy-qa.yml)** | Manual Dispatch | Tears down and deletes all QA infrastructure resources | **AWS QA Cluster** |


