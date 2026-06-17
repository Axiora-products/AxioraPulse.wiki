# Architecture Deep Dive & Data Flow

Axiora Pulse utilizes a decoupled architecture where backend containers and database resources are secured in private subnets, exposed only via a public ALB or CloudFront CDN.

---

## 🗺️ System Topology Diagram

![System Architecture Diagram](axiorapulse_system_topology.png)

<details>
<summary>💻 View Mermaid Text Source Code</summary>

```mermaid
graph TD
    subgraph Clients ["Client Layer"]
        User([End User / Respondent])
    end

    subgraph AWS_Cloud ["AWS Cloud (ap-south-1)"]
        subgraph Public_Subnets ["Public Layer (Load Balancing & CDN)"]
            CF[CloudFront CDN - QA/Dev Frontend]
            ALB[AWS Application Load Balancer]
        end

        subgraph Private_Subnets ["Private Layer (Isolated Compute & DB)"]
            FE_ECS[Frontend Nginx Container - Prod]
            BE_ECS[Backend FastAPI Container]
            DB[(RDS PostgreSQL 16.13 DB)]
        end
    end

    subgraph External_APIs ["External SaaS Integrations"]
        AWS_Cog[AWS Cognito User Pools]
        AWS_SES[AWS Simple Email Service]
        AWS_SNS[AWS SNS SMS]
        OpenAI[OpenAI GPT API]
        Razorpay[Razorpay Payment Gateway]
    end

    %% Client Routing
    User -->|HTTPS| CF
    User -->|HTTP/S: 80 / 8000| ALB

    %% Cloud Resource Communication
    CF -->|Fetch Assets| S3[(S3 Bucket - QA/Dev)]
    ALB -->|Forward Port 80| FE_ECS
    ALB -->|Forward Port 8000| BE_ECS
    FE_ECS -->|Internal API Call| BE_ECS
    BE_ECS -->|SQLAlchemy: 5432| DB

    %% Backend External Integration
    BE_ECS -->|Auth Validation| AWS_Cog
    BE_ECS -->|Email Notifications| AWS_SES
    BE_ECS -->|SMS OTP Verification| AWS_SNS
    BE_ECS -->|Survey Analytics Insights| OpenAI
    BE_ECS -->|Subscription Billing| Razorpay
```

</details>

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


## ☁️ AWS Production Network Topology & Infrastructure

The production stack is deployed in the AWS region `<AWS_REGION>` via AWS CDK. To ensure strict isolation:

* **VPC Layout**: Spans two Availability Zones (AZs) for high availability.
  * **Public Subnets**: Houses the external Application Load Balancer (ALB).
  * **Private Subnets (Egress Only)**: Houses the FastAPI ECS Fargate task containers and the RDS PostgreSQL instance. Fargate tasks use NAT Gateways (2 in Prod for HA, 1 in Dev/QA to optimize costs) to interact with public external APIs (Gemini, Razorpay, SES).
* **Traffic Flow**: 
  * **Frontend (Dev/QA)**: Deployed to an S3 bucket and served serverless via CloudFront CDN.
  * **Frontend (Production)**: Currently packaged as an Nginx container and runs as an ECS Fargate service alongside the backend (traffic routed via ALB on port 80). *Note: Migration to the S3 + CloudFront serverless hosting model for Production is active and currently a Work In Progress.*
  * **Backend (All Environments)**: Runs as a FastAPI container on ECS Fargate (traffic routed via ALB on port 8000).
* **VPC Flow Logs**: Enabled in the Production VPC for audit and security analysis.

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


