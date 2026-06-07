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

## 🗄️ Database Model Mappings

All models extend the SQLAlchemy base class and reside in `db/models.py`. Foreign key constraints and cascade delete operations are strictly defined:

```mermaid
classDiagram
    class Tenant {
        +UUID id
        +String name
        +String slug
        +String plan
        +String primary_color
        +List approved_domains
        +DateTime created_at
    }
    class UserProfile {
        +UUID id
        +String email
        +String full_name
        +String password_hash
        +String cognito_sub
        +RoleEnum role
        +UUID tenant_id
        +Boolean is_active
        +Boolean is_internal
        +String account_status
    }
    class Survey {
        +UUID id
        +String title
        +String slug
        +SurveyStatusEnum status
        +UUID tenant_id
        +UUID created_by
    }
    class SurveyQuestion {
        +UUID id
        +UUID survey_id
        +String question_text
        +QuestionTypeEnum question_type
        +Boolean is_required
        +Integer sort_order
    }
    class SurveyResponse {
        +UUID id
        +UUID survey_id
        +String session_token
        +String respondent_email
        +ResponseStatusEnum status
        +DateTime started_at
        +DateTime completed_at
    }
    class SurveyAnswer {
        +UUID id
        +UUID response_id
        +UUID question_id
        +String answer_value
        +JSON answer_json
    }
    class Subscription {
        +UUID id
        +UUID tenant_id
        +UUID plan_id
        +String status
    }
    class Payment {
        +UUID id
        +UUID tenant_id
        +UUID subscription_id
        +String razorpay_payment_id
        +Integer amount_paise
    }

    Tenant "1" *-- "many" UserProfile : owns
    Tenant "1" *-- "many" Survey : owns
    Tenant "1" *-- "many" Subscription : has
    Survey "1" *-- "many" SurveyQuestion : contains
    Survey "1" *-- "many" SurveyResponse : receives
    SurveyResponse "1" *-- "many" SurveyAnswer : collects
    UserProfile "1" *-- "many" Survey : creates
```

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
