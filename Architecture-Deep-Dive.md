# Architecture Deep Dive & Data Flow

Axiora Pulse is designed with a decoupled frontend/backend system architecture. The database layer and core compute containers reside in private subnets, exposing only public-facing load balancers and Vite ports.

---

## 🗺️ System Topology Diagram

```mermaid
graph TD
    User([End User / Respondent]) -->|HTTPS: 5173| FE[React Frontend Container]
    User -->|HTTPS: 8000| ALB[AWS Application Load Balancer]
    ALB -->|Forward| BE[FastAPI Backend Container]
    BE -->|SQLAlchemy| DB[(PostgreSQL 17 DB)]
    BE -->|Mock AWS: 4566| FL[Floci Mock AWS Container]
    BE -->|Cognito API| AWS_Cog[AWS Cognito User Pools]
    BE -->|SES API| AWS_SES[AWS Simple Email Service]
    BE -->|Gemini API| Gemini[Google Gemini Pro AI]
    BE -->|Payments API| Razorpay[Razorpay Payment Gateway]
```

---

## 📦 Component Architecture

### 1. Frontend Layer (React + Vite)
The user interface is built as a single-page application (SPA) optimized for mobile responsiveness and performance:
* **`SurveyRespond.jsx`**: The respondent experience, featuring auto-save tracking, active exit detection, and speech-to-text response recording.
* **`SurveyAnalytics.jsx`**: Visual charts, dashboard stats, NPS/CSAT widgets, and AI-generated text summary feeds.
* **`Settings.jsx`**: Organisational settings including tenant naming, theme colors, and approved domain configuration.

### 2. Backend Layer (FastAPI)
The backend is structured into clear layers to maintain code separation and testability:
* **`app/main.py`**: Uvicorn server configuration, middleware stack (CORS, slowapi rate-limiting), and router registrations.
* **`routes/`**: Route handlers grouped by concern (e.g., `routes/surveys.py`, `routes/users.py`, `routes/responses.py`, `routes/ai.py`).
* **`services/`**: Business logic engines, such as `email_service.py` and `feature_gate.py` (plan-based limits checking).
* **`db/`**: SQLAlchemy context setups (`database.py`) and schema-declarative database models (`models.py`).

---



## 🔗 Third-Party Integration Flows

### AWS Cognito Integration
Cognito serves as our identity provider. When a user logs in, the React frontend receives an JWT ID token, which is passed in the `Authorization: Bearer <token>` header on backend requests. The backend parses the token, extracts the `sub` claim, and identifies the corresponding `UserProfile` record.

### Google Gemini AI Flow
Gemini analyzes survey metrics to output executive summaries, CSAT/NPS feedback reports, and competitor persona analyses:

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer User
    participant BE as FastAPI Backend
    participant DB as PostgreSQL
    participant AI as Gemini Pro API

    Dev->>BE: GET /ai/surveys/{id}/insights
    BE->>DB: Fetch survey, questions, and responses
    DB-->>BE: Survey Context Data
    BE->>BE: Generate Structured Analysis Prompt
    BE->>AI: POST /v1beta/models/gemini-pro:generateContent
    Note over AI: Processes NPS stats, CSAT scores,<br/>and question responses
    AI-->>BE: Return JSON-formatted AI Insights
    BE->>BE: Parse and validate schema
    BE-->>Dev: Return HTTP 200 (Insights Object)
```

---

## ☁️ AWS Production Network Topology & Infrastructure

The production stack is deployed in the AWS region `ap-south-1` via AWS CDK. To ensure strict isolation:

* **VPC Layout**: Spans two Availability Zones (AZs) for high availability.
  * **Public Subnets**: Houses the external Application Load Balancer (ALB).
  * **Private Subnets (Egress Only)**: Houses the FastAPI ECS Fargate task containers and the RDS PostgreSQL instance. Fargate tasks use NAT Gateways (2 in Prod for HA, 1 in Dev/QA to optimize costs) to interact with public external APIs (Gemini, Razorpay, SES).
* **Traffic Flow**: 
  * In Dev/QA, the frontend is deployed to an S3 bucket served by CloudFront.
  * In Production, the frontend is packaged as an Nginx container and runs as a Fargate service alongside the backend. All traffic passes through the ALB on ports 80 (routed to frontend) and 8000 (routed to backend).
* **VPC Flow Logs**: Enabled in the Production VPC for audit and security analysis.

---

## 🛡️ IAM Scopes & OIDC Federation

We enforce the principle of least privilege using granular AWS IAM roles:

### 1. GitHub Actions OIDC Deployer Role (`GitHubActionsDeployerRole`)
Assumed via OIDC federation by GitHub Actions to perform QA/Production deployments:
* **ECR Scopes**: Permission to fetch authorization tokens and push images to `${AWS_ACCOUNT}.dkr.ecr.ap-south-1.amazonaws.com/axiora/*`.
* **ECS Scopes**: Permission to register task definitions, update services, and describe service/task states.
* **CDK Scopes**: Permission to assume CDK bootstrap execution/deploy roles (`cdk-hnb659fds-deploy-*`).
* **Secrets Manager**: Scoped permission to fetch secret values under the `/axiorapulse/*` path.
* **Trust Policy**: Configured with strict repository matching conditions:
  ```json
  "StringLike": {
    "token.actions.githubusercontent.com:sub": "repo:Axiora-products/AxioraPulse:*"
  }
  ```

### 2. ECS Task Execution Role & Task Role
* **Execution Role**: Used by the ECS agent to pull container images from ECR and fetch secrets/SSM parameters. Scoped to read values in the `/axiorapulse/${ENV}/*` parameter path and database secret ARNs.
* **Task Role**: Used by the running container code. Granted read-only access to SSM (`AmazonSSMReadOnlyAccess`) and permission to publish SMS notifications to any phone number via Amazon SNS (`sns:Publish`).

---

## 🔑 Application Configuration & Secrets Management

We separate static configuration from sensitive database/API credentials:

* **Secrets Manager**: Used to generate and store database credentials dynamically (`/axiorapulse/${ENV}/db-credentials`). The CDK stack automatically creates the DB user/password and exposes the secret ARN.
* **SSM Parameter Store**: Used to host non-sensitive parameters referenced by the backend and frontend at build/runtime:
  * `/axiorapulse/${ENV}/DB_HOST` — Database endpoint address.
  * `/axiorapulse/${ENV}/DB_PORT` — Database port (default `5432`).
  * `/axiorapulse/${ENV}/DB_NAME` — Database name (default `nexpulse`).
  * `/axiorapulse/${ENV}/DB_SECRET_ARN` — Database credentials secret ARN.
  * `/axiorapulse/${ENV}/COGNITO_USER_POOL_ID` — AWS Cognito User Pool ID.
  * `/axiorapulse/${ENV}/COGNITO_APP_CLIENT_ID` — AWS Cognito App Client ID.
  * `/axiorapulse/${ENV}/ECS_CLUSTER_NAME` — Target ECS Cluster Name.
  * `/axiorapulse/${ENV}/FRONTEND_URL` — Base URL of the deployed application.

---

## 💬 Real-Time Messaging & Notifications Routing

Axiora Pulse sends verification OTPs and survey distribution alerts through dedicated communication channels:

### 1. SMS (One-Time Passwords)
* **Provider**: Amazon Simple Notification Service (SNS) Transactional SMS.
* **Sender ID**: Configured as `AxioraPulse`.
* **Environment Fallback**: In non-production environments (Dev/QA), SMS sends are intercepted and logged to stdout for developer convenience.

### 2. WhatsApp Channels
* **Option A (Meta Cloud API)**: Directly interfaces with Meta's Graph API (`https://graph.facebook.com/v18.0/{PHONE_NUMBER_ID}/messages`). Requires a Meta developer account token and phone ID.
* **Option B (Twilio Broker)**: Standard fallback broker interfacing with the Twilio SMS/WhatsApp endpoint.
* **Option C (Local Mock Simulation)**: If no API keys are present in the environment variables, the system automatically simulates network latency and prints the messages to console logs, maintaining a 5% routing failure rate simulation for phone numbers ending in `9` to support testing robust retry logic in the frontend.


---

## 🔒 CORS & Application Rate Limiting

To secure the API while keeping compatibility with our client interfaces, the application implements standard middlewares:

### 1. CORS Configuration
* **Middleware**: FastAPI `CORSMiddleware`.
* **Configuration**: Set to allow any origin (`allow_origins=["*"]`) and any method/header. Because token-based authentication is used (sent via the `Authorization: Bearer <token>` header) rather than cookie-based sessions, `allow_credentials` is set to `False`. This allows robust, cross-origin communication without compromising security.

### 2. Application Rate Limiting
The API handles traffic peaks and protects routes using the `slowapi` library (utilizing client IP parsing `get_remote_address` as the limiting key). Endpoints are gated under the following limits:
* **Authentication (`/auth/*`)**:
  * Signup: `5/minute`
  * Login / Verify token: `20/minute` to `30/minute`
  * Password Reset / Request OTP: `5/minute`
* **OTP Verification (`/otp/*`)**:
  * Create verification OTP / Send SMS: `3/minute`
  * Check verification code: `5/minute`
* **Survey Operations (`/surveys/*`)**:
  * Create survey: `10/minute`
  * Public survey fetch: `120/minute` (optimized for response load)
  * Update survey: `20/minute`
* **AI Processing (`/ai/*`)**:
  * Analyze survey results / CSAT insights: `3/minute` to `5/minute` (due to external LLM provider quotas)
  * Custom query generation: `30/minute`
* **Users & Profile Management (`/users/*`)**:
  * Update username / details: `3/minute`
  * Invite team member: `2/minute`


