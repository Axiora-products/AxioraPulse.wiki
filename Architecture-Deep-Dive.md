# Architecture Deep Dive & Data Flow

Axiora Pulse utilizes a decoupled cloud infrastructure where web assets, backend APIs, and data resources are separated and secured.

---

## 🗺️ System Topology Diagram

![System Architecture Diagram](axiorapulse_system_topology.jpg)

[🎨 Open and edit this diagram in Excalidraw](https://excalidraw.com/#json=hcehUTeMyadhIFsDX8z3u,jGS75Mlvm5lzj0Nlz6yMPA) | [📄 Download Excalidraw Source File](axiorapulse_system_topology.excalidraw)

<details>
<summary>💻 View Mermaid Text Source Code</summary>

```mermaid
graph TD
    subgraph Clients ["Client Layer"]
        User([End User / Respondent])
    end

    subgraph AWS_Cloud ["AWS Cloud (ap-south-1)"]
        subgraph Public_Subnets ["Public Layer (Load Balancing & CDN)"]
            CF[CloudFront CDN]
            ALB[AWS Application Load Balancer]
        end

        subgraph Private_Subnets ["Private Layer (Isolated Compute & DB)"]
            S3[(S3 Bucket)]
            BE_ECS[Backend FastAPI Container]
            DB[(RDS PostgreSQL DB)]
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
    User -->|API Call: 8000| ALB

    %% Cloud Resource Communication
    CF -->|Fetch Assets| S3
    ALB -->|Forward Port 8000| BE_ECS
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

## ☁️ Infrastructure & Traffic Routing

The system is deployed via AWS CDK across two Availability Zones for high availability:

* **VPC Subnets**:
  * **Public Subnets**: External ALB routes API requests.
  * **Private Subnets**: Securely isolates FastAPI ECS Fargate tasks and the RDS PostgreSQL instance. Compute instances connect to external SaaS APIs via NAT Gateways.
* **Environment Configuration**:
  * **Frontend (QA/Dev)**: Hosted serverless on AWS S3 and served via CloudFront CDN.
  * **Frontend (Production)**: Runs inside an Nginx container on ECS Fargate (routing via ALB on Port 80) as a temporary transition phase before migrating to the S3 + CloudFront serverless model.
  * **Backend (All Environments)**: FastAPI application running on ECS Fargate (routing via ALB on Port 8000).
* **Monitoring**: VPC Flow Logs are enabled on Production for security and audit analysis.


