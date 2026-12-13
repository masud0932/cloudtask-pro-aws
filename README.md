# CloudTask Pro · Three-Tier AWS Deployment

CloudTask Pro is a task management app for organizing projects, managing tasks, and viewing dashboard metrics. I provisioned its AWS infrastructure with Terraform and built a Jenkins pipeline that deploys the React frontend and Dockerized Node.js API on every push to GitHub.

## Architecture

## Architecture

```mermaid
flowchart TB
    subgraph INFRA["Infrastructure as Code"]
        direction LR
        TF["Terraform<br/>Development environment"]
        IAM["AWS IAM<br/>Roles and policies"]
        TF -.->|Defines| IAM
    end

    subgraph CICD["CI/CD and deployment"]
        direction LR
        GitHub["GitHub repository"]
        Jenkins["Jenkins on EC2"]
        Hub["Docker Hub"]
        SSM["AWS Systems Manager<br/>Run Command"]

        GitHub -->|Push webhook| Jenkins
        Jenkins -->|Publishes API image| Hub
        Jenkins -->|Starts deployment| SSM
    end

    subgraph APP["Application runtime"]
        direction TB
        Browser["User browser"]
        CF["Amazon CloudFront"]
        S3["Amazon S3<br/>React and Vite frontend"]

        subgraph VPC["AWS VPC"]
            direction TB
            ALB["Public Application Load Balancer"]
            EC2["EC2 Auto Scaling group<br/>Dockerized Node.js and Express API"]
            RDS["Amazon RDS for PostgreSQL<br/>Private subnets"]

            ALB -->|Routes API requests| EC2
            EC2 -->|Reads and writes data| RDS
        end

        Browser -->|Loads dashboard| CF
        CF -->|Fetches static files| S3
        Browser -->|Calls API| ALB
    end

    subgraph OPS["Security and observability"]
        direction LR
        Secrets["AWS Secrets Manager"]
        CW["Amazon CloudWatch"]
        SNS["Amazon SNS"]
        CW -->|Sends alarm notifications| SNS
    end

    TF -.->|Provisions networking and compute| VPC
    TF -.->|Provisions distribution| CF
    TF -.->|Provisions frontend bucket| S3
    TF -.->|Configures alarms| CW
    IAM -.->|Grants deployment access| Jenkins
    IAM -.->|Grants runtime access| EC2

    Jenkins -->|Uploads frontend build| S3
    Jenkins -->|Invalidates cache| CF
    SSM -->|Runs deployment command| EC2
    EC2 -->|Pulls API image| Hub

    EC2 -->|Retrieves runtime credentials| Secrets
    EC2 -->|Sends logs| CW
    ALB -->|Publishes target metrics| CW

    classDef infra fill:#EDE9FE,stroke:#7C3AED,color:#2E1065,stroke-width:1.5px
    classDef delivery fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:1.5px
    classDef runtime fill:#D1FAE5,stroke:#059669,color:#022C22,stroke-width:1.5px
    classDef ops fill:#FEF3C7,stroke:#B45309,color:#451A03,stroke-width:1.5px

    class TF,IAM infra
    class GitHub,Jenkins,Hub,SSM delivery
    class Browser,CF,S3,ALB,EC2,RDS runtime
    class Secrets,CW,SNS ops

    style INFRA fill:#F5F3FF,stroke:#7C3AED,color:#2E1065
    style CICD fill:#EFF6FF,stroke:#2563EB,color:#172554
    style APP fill:#ECFDF5,stroke:#059669,color:#022C22
    style VPC fill:#F0FDFA,stroke:#0F766E,color:#134E4A,stroke-dasharray:5 3
    style OPS fill:#FFFBEB,stroke:#B45309,color:#451A03
```
## Architecture and Deployment

```mermaid
flowchart TB
    TF["Terraform · Provisions AWS infrastructure"]

    subgraph DELIVERY["CI/CD deployment"]
        GH["GitHub push"] -->|Webhook| J["Jenkins on EC2"]
        J -->|Publishes API image| DH["Docker Hub"]
        J -->|Starts backend deployment| SSM["AWS Systems Manager"]
    end

    subgraph AWS["AWS application runtime"]
        direction TB
        U["User browser"]
        CF["CloudFront"]
        S3["S3 · React frontend"]

        subgraph VPC["AWS VPC"]
            ALB["Application Load Balancer"]
            API["EC2 Auto Scaling · Dockerized Node.js API"]
            DB["RDS PostgreSQL · Private subnets"]
            ALB --> API --> DB
        end

        U -->|Loads dashboard| CF --> S3
        U -->|Calls API| ALB
    end

    subgraph OPS["Security and monitoring"]
        SM["AWS Secrets Manager"]
        CW["Amazon CloudWatch"] -->|Alarm notifications| SNS["Amazon SNS"]
    end

    TF -.->|Provisions networking, compute, and storage| AWS
    J -->|Uploads frontend build| S3
    J -->|Invalidates cache| CF
    SSM -->|Runs deployment command| API
    API -->|Pulls published image| DH
    API -->|Retrieves credentials| SM
    API -->|Sends logs| CW

    classDef provision fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef delivery fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef runtime fill:#DCFCE7,stroke:#15803D,color:#14532D
    classDef ops fill:#FEF3C7,stroke:#B45309,color:#451A03

    class TF provision
    class GH,J,DH,SSM delivery
    class U,CF,S3,ALB,API,DB runtime
    class SM,CW,SNS ops

    style DELIVERY fill:#EFF6FF,stroke:#2563EB,color:#172554
    style AWS fill:#F0FDF4,stroke:#15803D,color:#14532D
    style VPC fill:#FFFFFF,stroke:#15803D,color:#14532D,stroke-dasharray:4 3
    style OPS fill:#FFFBEB,stroke:#B45309,color:#451A03
```

**Purple** · Terraform provisioning  
**Blue** · CI/CD deployment  
**Green** · User traffic and application runtime  
**Amber** · Security and monitoring

See the [deployment guide](docs/deployment.md) for Terraform setup, Jenkins configuration, and deployment verification.
## Architecture and Deployment

```mermaid
flowchart TB
    U["User browser"]
    TF["Terraform · AWS infrastructure"]

    subgraph DELIVERY["CI/CD deployment"]
        GH["GitHub push"] -->|Webhook| J["Jenkins on EC2"]
        J -->|Publishes API image| DH["Docker Hub"]
        J -->|Starts backend deployment| SSM["AWS Systems Manager"]
    end

    subgraph AWS["AWS application runtime"]
        direction TB
        CF["Amazon CloudFront"] -->|Fetches frontend files| S3["Amazon S3 · React frontend"]

        subgraph VPC["AWS VPC"]
            ALB["Application Load Balancer"]
            API["EC2 Auto Scaling · Dockerized Node.js API"]
            DB["RDS PostgreSQL · Private subnets"]
            ALB -->|Routes API requests| API
            API -->|Reads and writes data| DB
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
    API -->|Pulls published image| DH
    API -->|Retrieves credentials| SM
    API -->|Sends logs| CW

    classDef user fill:#F8FAFC,stroke:#64748B,color:#0F172A
    classDef provision fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef delivery fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef runtime fill:#DCFCE7,stroke:#15803D,color:#14532D
    classDef ops fill:#FEF3C7,stroke:#B45309,color:#451A03

    class U user
    class TF provision
    class GH,J,DH,SSM delivery
    class CF,S3,ALB,API,DB runtime
    class SM,CW,SNS ops

    style DELIVERY fill:#EFF6FF,stroke:#2563EB,color:#172554
    style AWS fill:#F0FDF4,stroke:#15803D,color:#14532D
    style VPC fill:#FFFFFF,stroke:#15803D,color:#14532D,stroke-dasharray:4 3
    style OPS fill:#FFFBEB,stroke:#B45309,color:#451A03
```

**Purple** · Terraform provisioning  
**Blue** · CI/CD deployment  
**Green** · Application runtime  
**Amber** · Security and monitoring

See the [deployment guide](docs/deployment.md) for Terraform setup, Jenkins configuration, and deployment verification.

## Architecture and Deployment

```mermaid
flowchart TB
    U["User browser"]
    TF["Terraform · AWS infrastructure"]

    subgraph DELIVERY["CI/CD deployment"]
        GH["GitHub push"] -->|Webhook| J["Jenkins on EC2"]
        J -->|Publishes API image| DH["Docker Hub"]
        J -->|Starts backend deployment| SSM["AWS Systems Manager"]
    end

    subgraph AWS["AWS application runtime"]
        CF["Amazon CloudFront"] -->|Fetches frontend files| S3["Amazon S3 · React frontend"]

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
    API -->|Pulls published image| DH
    API -->|Retrieves credentials| SM
    API -->|Sends logs| CW

    classDef user fill:#F8FAFC,stroke:#64748B,color:#0F172A
    classDef provision fill:#EDE9FE,stroke:#7C3AED,color:#2E1065
    classDef delivery fill:#DBEAFE,stroke:#2563EB,color:#172554
    classDef runtime fill:#DCFCE7,stroke:#15803D,color:#14532D
    classDef ops fill:#FEF3C7,stroke:#B45309,color:#451A03
    classDef publicSubnet fill:#FFE4E6,stroke:#BE123C,color:#881337
    classDef privateSubnet fill:#E2E8F0,stroke:#475569,color:#1E293B

    class U user
    class TF provision
    class GH,J,DH,SSM delivery
    class CF,S3 runtime
    class ALB publicSubnet
    class API,DB privateSubnet
    class SM,CW,SNS ops

    style DELIVERY fill:#EFF6FF,stroke:#2563EB,color:#172554
    style AWS fill:#F0FDF4,stroke:#15803D,color:#14532D
    style VPC fill:#FFFFFF,stroke:#15803D,color:#14532D,stroke-dasharray:4 3
    style PUBLIC fill:#FFF1F2,stroke:#BE123C,color:#881337,stroke-width:2px
    style PRIVATE fill:#F1F5F9,stroke:#475569,color:#1E293B,stroke-width:2px
    style OPS fill:#FFFBEB,stroke:#B45309,color:#451A03
```

**Purple** · Terraform provisioning  
**Blue** · CI/CD deployment  
**Green** · Application runtime  
**Amber** · Security and monitoring

See the [deployment guide](docs/deployment.md) for Terraform setup, Jenkins configuration, and deployment verification.

## CI/CD

A GitHub webhook triggers the Jenkins pipeline. Jenkins builds and syncs the frontend to S3, then invalidates the CloudFront cache. It builds and publishes the backend image to Docker Hub and uses AWS Systems Manager Run Command to deploy the image to the EC2 application instances.

![Jenkins pipeline execution](screenshots/jenkins-pipeline.jpg)

## Deployment verification

- Verified that the frontend loaded through CloudFront and could call the backend API through the load balancer.
- Confirmed healthy load balancer targets, a running API container, and PostgreSQL connectivity.
- Confirmed successful Systems Manager deployment execution and checked CloudWatch logs and alarms.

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

