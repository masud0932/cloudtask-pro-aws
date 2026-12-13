# CloudTask Pro · Three-Tier AWS Deployment

CloudTask Pro is a task management app for organizing projects, managing tasks, and viewing dashboard metrics. I provisioned its AWS infrastructure with Terraform and built a Jenkins pipeline that deploys the React frontend and Dockerized Node.js API on every push to GitHub.

## Architecture

![CloudTask Pro AWS architecture](screenshots/Architecture.png)

| Tier | Implementation |
| --- | --- |
| Frontend | CloudFront serves the React and Vite build from Amazon S3. |
| Application | An Application Load Balancer routes API traffic to Docker containers on EC2 instances in an Auto Scaling group. |
| Data | The API connects to Amazon RDS for PostgreSQL in private subnets. |

Security groups restrict traffic between the load balancer, application instances, and database. AWS Secrets Manager stores runtime credentials, while IAM roles control access to secrets and deployment operations. CloudWatch provides logs, metrics, and alarms, with SNS delivering notifications.

## CI/CD

A GitHub webhook triggers the Jenkins pipeline. Jenkins builds and syncs the frontend to S3, then invalidates the CloudFront cache. It builds and publishes the backend image to Docker Hub and uses AWS Systems Manager Run Command to deploy the image to the EC2 application instances.

![Jenkins pipeline execution](screenshots/jenkins-pipeline.png)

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
| [Dashboard screenshot](screenshots/frontend-dashboard.png) | The running task management interface |

