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

## 🔑 Cognito & SSM Seeding Workflow

During startup, the local stack performs a self-healing seeding process:
1. **Floci AWS Mocking**: Starts the mock server on port `4566`.
2. **SSM & Cognito Mock Seeding**: The orchestrator runs `init_local_aws.py` inside the backend container. This registers local SSM parameters and creates the dev Cognito User Pool.
   * **Custom Seeding template**: The script checks for a template file at `backend/.env.local.template`. If not found, it creates one with default mock parameters. You can add your custom development secrets (like actual Google Gemini keys, payment sandbox credentials, etc.) here. They will be overlayed onto the mock SSM parameter store upon next container startup.
3. **Database User Sync**: The orchestrator triggers an idempotent Python script inside the backend container that connects to the mock Cognito user list, fetches all registered users, and seeds their `UserProfile` and `Tenant` records inside the PostgreSQL database (setting `is_internal=True` to bypass payment locks for dev users).


---

## 🛠️ Local Migrations & Volumes Runbook

### Running migrations locally:
If you create or modify a database model, generate and apply migrations inside the backend container:
```bash
# Generate a new migration file
docker exec -it pulse-backend alembic revision --autogenerate -m "add_my_column"

# Apply migrations
docker exec -it pulse-backend alembic upgrade head
```

### Resetting database volume:
If your database schema gets corrupted or out of sync, run a full volume wipe:
```bash
# Teardown the stack and erase database storage volume
./run-local.sh --down
docker compose -f docker-compose.local.yml down -v

# Start clean
./run-local.sh --rebuild
```
