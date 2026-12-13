# CloudTask Pro · Three-Tier AWS Deployment

CloudTask Pro is a task management app for organizing projects, managing tasks, and viewing dashboard metrics. I provisioned its AWS infrastructure with Terraform and built a Jenkins pipeline that deploys the React frontend and Dockerized Node.js API on every push to GitHub.

## Engineering highlights

- **Repeatable AWS infrastructure.** I used Terraform to provision the three-tier environment, with an internet-facing load balancer routing API requests to an EC2 Auto Scaling group and PostgreSQL running in private subnets.
- **Automated frontend and backend releases.** I built a Jenkins pipeline that deploys the frontend to S3, invalidates the CloudFront cache, and uses AWS Systems Manager to roll out the Docker image to EC2.
- **Runtime credentials and monitoring.** I used IAM roles and AWS Secrets Manager to manage credential access, and CloudWatch alarms with SNS to surface operational issues.

## Deployment verification

- Verified that the frontend loaded through CloudFront and could call the backend API through the load balancer.
- Confirmed healthy load balancer targets, a running API container, and PostgreSQL connectivity.
- Confirmed successful Systems Manager deployment execution and checked CloudWatch logs and alarms.

## Architecture

```mermaid
flowchart TB
    U["User browser"]
    TF["Terraform · AWS infrastructure"]

    subgraph DELIVERY["CI/CD deployment"]
        GH["GitHub push"] -->|Webhook| J["Jenkins on EC2"]
        J -->|Publishes API image| DH["Docker Hub"]
        J -->|Starts deployment| SSM["AWS Systems Manager"]
    end

    subgraph AWS["AWS application runtime"]
        direction TB
        subgraph FRONTEND["Frontend delivery"]
            CF["Amazon CloudFront"] -->|Fetches frontend files| S3["Amazon S3 · React frontend"]
        end

        subgraph VPC["AWS VPC"]
            subgraph PUBLIC["Public subnets"]
                ALB["Internet-facing Application Load Balancer"]
            end

            subgraph PRIVATE["Private subnets"]
                API["EC2 Auto Scaling · Dockerized Node.js API"]
                DB["Amazon RDS for PostgreSQL"]
                API -->|Reads and writes data| DB
            end

            ALB -->|Routes API requests| API
        end
    end

    subgraph OPS["Security and monitoring"]
        SM["AWS Secrets Manager"]
        CW["Amazon CloudWatch"] -->|Alarm notifications| SNS["Amazon SNS"]
    end

    U -->|Loads dashboard| CF
    U -->|Calls API| ALB
    TF -.->|Provisions AWS resources| AWS
    J -->|Uploads frontend build| S3
    J -->|Invalidates cache| CF
    SSM -->|Runs deployment command| API
    DH -->|Image pulled by EC2| API
    API -->|Retrieves credentials| SM
    API -->|Sends logs| CW

    classDef user fill:#F8FAFC,stroke:#64748B,color:#0F172A
    classDef provision fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef delivery fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef frontend fill:#DCFCE7,stroke:#15803D,color:#14532D
    classDef subnet fill:#E2E8F0,stroke:#475569,color:#1E293B
    classDef ops fill:#FEF3C7,stroke:#B45309,color:#451A03

    class U user
    class TF provision
    class GH,J,DH,SSM delivery
    class CF,S3 frontend
    class ALB,API,DB subnet
    class SM,CW,SNS ops

    style FRONTEND fill:#ECFDF5,stroke:#15803D,color:#14532D
    style DELIVERY fill:#EFF6FF,stroke:#2563EB,color:#172554
    style AWS fill:#F0FDF5,stroke:#15803D,color:#14532D
    style VPC fill:#FFFFFF,stroke:#64748B,color:#1E293B,stroke-dasharray:4 3
    style PUBLIC fill:#F1F5F9,stroke:#475569,color:#1E293B,stroke-width:2px
    style PRIVATE fill:#F1F5F9,stroke:#475569,color:#1E293B,stroke-width:2px
    style OPS fill:#FFFBEB,stroke:#B45309,color:#451A03
```

**Diagram colors:** Purple for Terraform, blue for CI/CD, green for frontend services, slate for public and private subnets, and amber for security and monitoring.

| Tier | Implementation |
| --- | --- |
| Frontend | CloudFront serves the React and Vite build from Amazon S3. |
| Application | An Application Load Balancer routes API traffic to Docker containers on EC2 instances in an Auto Scaling group. |
| Data | The API connects to Amazon RDS for PostgreSQL in private subnets. |

Security groups restrict traffic between the load balancer, application instances, and database. AWS Secrets Manager stores runtime credentials, while IAM roles control access to secrets and deployment operations. CloudWatch provides logs, metrics, and alarms, with SNS delivering notifications.

## CI/CD Pipeline

A GitHub webhook triggers the Jenkins pipeline. Jenkins builds and syncs the frontend to S3, then invalidates the CloudFront cache. It builds and publishes the backend image to Docker Hub and uses AWS Systems Manager Run Command to deploy the image to the EC2 application instances.

![Jenkins pipeline execution](screenshots/jenkins-pipeline.jpg)

## Run locally

Install Git and Docker with the Compose plugin, then run:

```bash
git clone https://github.com/masud0932/cloudtask-pro-aws.git
cd cloudtask-pro-aws
docker compose up --build
```

Open the dashboard at <http://localhost:80>. The backend runs at <http://localhost:3000>.

## Explore the project

| Resource | What it covers |
| --- | --- |
| [Terraform environment](terraform/environments/dev) | AWS infrastructure provisioning |
| [Deployment guide](docs/deployment.md) | Terraform, Jenkins, validation, monitoring, and cleanup |
| [Troubleshooting guide](docs/troubleshooting.md) | Build, deployment, configuration, and database issues resolved during implementation |
| [Dashboard screenshot](screenshots/frontend-dashboard.jpg) | The running task management interface |
