# Local Development Guide

The local development stack uses containerization to replicate the production environment. AWS resources are mocked locally using the **Floci** container, removing the need for active AWS credentials during standard offline development.

---

## 🗺️ Local Container Architecture

![Local Container Architecture](axiorapulse_local_architecture_v2.jpg)

[🎨 Open and edit this diagram in Excalidraw](https://excalidraw.com/#json=S7n88Pz8_sjGpug2CHM7o,HeMZ7sciSm8zRMqLDJPPYg) | [📄 Download Excalidraw Source File](axiorapulse_local_architecture.excalidraw)

<details>
<summary>💻 View Mermaid Text Source Code</summary>

```mermaid
graph LR
    subgraph Local_Dev_Machine ["Local Dev Machine"]
        Orchestrator[run-local.sh / run-local.ps1] -->|Up / Build| Compose[Docker Compose]
        Compose --> Backend[pulse-backend:8000]
        Compose --> Frontend[pulse-frontend:5173]
        Compose --> DB[pulse-db:5432]
        Compose --> Floci[pulse-floci:4566]
        Backend -->|Query| DB
        Backend -->|Mock SSM & Cognito| Floci
        Frontend -->|API Call| Backend
    end
```

</details>

---

## ⚙️ Orchestrator Script Flags

To start, stop, rebuild, or test the stack, use the custom orchestrators (`./run-local.sh` or `.\run-local.ps1`).

| Option | Flag | Description |
| :--- | :--- | :--- |
| `-t` | `--test` | **Test Runner**: Launches DB & Floci, runs migrations and the pytest suite, then cleans up. |
| `-r` | `--rebuild` | **Force Rebuild**: Rebuilds frontend/backend Docker images and recreates volumes. |
| `-d` | `--down` | **Teardown**: Stops and tears down the active local container stack. |
| `-p [profile]` | `--profile [profile]` | **SSM Profile**: Overrides the target AWS profile to use. |
| `-e [env]` | `--env [env]` | **SSM Env**: Overrides the SSM parameter environment (e.g., `staging`, `production`). |

---

## 🔑 Self-Healing Startup Flow

The orchestrator script handles setup, seeding, and migration tasks automatically to ensure a clean, self-healing environment:

![Local Startup Flow](axiorapulse_local_startup.jpg)

[🎨 Open and edit this diagram in Excalidraw](https://excalidraw.com/#json=stV28aDPOja7BwO48nB-s,aTM1HGG5m7PLPhAUPV_8_Q) | [📄 Download Excalidraw Source File](axiorapulse_local_startup.excalidraw)

---

## ⚙️ Cognito, SSM & Database Seeding Workflow

During startup, the orchestrator runs the following automated initialization steps:
1. **Floci AWS Mocking**: Spins up the Floci mock server on port `4566`.
2. **SSM & Cognito Mock Seeding**: Runs `init_local_aws.py` inside the backend container. This registers local SSM parameters and creates the dev Cognito User Pool.
   * **Secret Prevention & Overrides (`.env.local.template`)**: The script generates a `backend/.env.local.template` file with default mock parameters if one doesn't exist. Developers can add actual API keys (e.g. real Gemini keys) in this file to test external integrations. This keeps actual keys secure and local, preventing accidental commits (which would trigger GitHub's active **Secret Scanning**).
3. **Automated Database Migrations**: Automatically runs `alembic upgrade head` to align the PostgreSQL schema with the latest models, removing the need for manual schema updates.
4. **Database User Sync**: Connects to the local Cognito user pool, retrieves dev user records, and idempotently seeds them into the local PostgreSQL database (setting `is_internal=True` to bypass payment walls).

---

## 🛠️ Local Migrations & Volumes Runbook

### Generating new migrations locally:
If you modify a SQLAlchemy database model, run this command to generate a new revision:
```bash
docker exec -it pulse-backend alembic revision --autogenerate -m "add_my_column"
```
*(The generated migration will automatically be applied upon the next `./run-local.sh` execution).*

### Resetting database volume:
To wipe database volumes and start from a clean state:
```bash
# Teardown the stack and erase database storage volume
./run-local.sh --down
docker compose -f docker-compose.local.yml down -v

# Start clean (automatically applies migrations and seeds users)
./run-local.sh --rebuild
```
