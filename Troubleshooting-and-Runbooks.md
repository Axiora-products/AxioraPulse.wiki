# Troubleshooting & Operations Runbook

This guide details recovery steps for common failures in the local stack and development workflow.

---

### 🚨 Runbook 1: Port Conflict (5432 or 8000 Already in Use)

#### Symptom:
Starting the local stack fails with `bind: address already in use` for port `5432` or `8000`.

#### Recovery Steps:
1. **Identify the Process**:
   Find the process blocking the port (on macOS/Linux):
   ```bash
   lsof -i :5432   # For database port
   lsof -i :8000   # For backend port
   ```
2. **Terminate the Process**:
   Kill the conflicting process:
   ```bash
   kill -9 <PID>
   ```
   *(Note: Local PostgreSQL services running on the host system are the most common cause of port 5432 conflicts).*
3. **Alternative**: Override ports in `docker-compose.local.yml` if you must run other local services.

---

### 🚨 Runbook 2: Database Migration Mismatch / Corruption

#### Symptom:
FastAPI fails to start with errors about database version mismatches, missing tables, or columns that don't match SQLAlchemy declarations.

#### Recovery Steps:
1. **Clear Docker Volumes**:
   The easiest fix in local development is to wipe the database volume and start fresh:
   ```bash
   ./run-local.sh --down
   docker compose -f docker-compose.local.yml down -v
   ```
2. **Rebuild & Restart**:
   Start the stack again with the rebuild flag:
   ```bash
   ./run-local.sh --rebuild
   ```

---

### 🚨 Runbook 3: Cognito Token Signature Verification Failures

#### Symptom:
Requests to authenticated backend routes return `401 Unauthorized`, and the logs show `JWSError: Signature verification failed` or clock skew warnings.

#### Recovery Steps:
1. **Reset Floci Mock Server**:
   The local Floci container may be out of sync or its public keys may have rotated. Restart the Floci container:
   ```bash
   docker compose -f docker-compose.local.yml restart pulse-floci
   ```
2. **Reseed local credentials**:
   Run the seeding script to regenerate frontend and backend environment files:
   ```bash
   ./run-local.sh --rebuild
   ```

---

### 🚨 Runbook 4: Docker Hub Connection Timeouts in CI/CD

#### Symptom:
GitHub Actions builds fail at the Docker build check with `Get "https://registry-1.docker.io/v2/": net/http: request canceled while waiting for connection`.

#### Recovery Steps:
1. **Retry Build**:
   This is a transient network issue on Docker Hub or the GitHub Actions runner.
2. **Action**: Open the failed action run on GitHub, click **Re-run jobs** (or **Re-run failed jobs**) in the top right.
