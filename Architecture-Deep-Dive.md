# Architecture Deep Dive & Data Flow

Axiora Pulse utilizes a decoupled architecture where backend containers and database resources are secured in private subnets, exposed only via a public ALB or CloudFront CDN.

---

## 🗺️ System Topology Diagram

![System Architecture Diagram](axiorapulse_system_topology.png)

[🎨 Open and edit this diagram in Excalidraw](https://excalidraw.com/#json=Wg32iFgZ6qsLZy2wx67A-,_X0acYgjDigWqSeeGn6cFg) | [📄 Download Excalidraw Source File](axiorapulse_system_topology.excalidraw)

<details>
<summary>💻 View Mermaid Text Source Code</summary>

```mermaid
graph TD
    subgraph Clients ["Client Layer"]
        User([End User / Respondent])
    end

    subgraph AWS_Cloud ["AWS Cloud (ap-south-1)"]
        subgraph Public_Subnets ["Public Layer (Load Balancing)"]
            ALB[AWS Application Load Balancer]
        end

        subgraph Private_Subnets ["Private Layer (Isolated Compute & DB)"]
            FE_ECS[Frontend Nginx Container]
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
    User -->|HTTP/S: 80 / 8000| ALB

    %% Cloud Resource Communication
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


