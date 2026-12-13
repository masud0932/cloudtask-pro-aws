# CloudTask Pro AWS Deployment

[Back to the project overview](../README.md)

## Provision the AWS environment

Install Terraform and the AWS CLI and configure AWS credentials for the target account. Review the environment settings before provisioning. Run the following from the repository root:

```bash
cd terraform/environments/dev
terraform init
terraform plan -out=tfplan
terraform apply tfplan
```

The development environment provisions the VPC and subnet routing, load balancer and EC2 Auto Scaling group, private RDS PostgreSQL instance, S3 and CloudFront frontend, IAM and security groups, Secrets Manager, and CloudWatch and SNS resources.

## Configure Jenkins

1. Set up Jenkins on the Amazon Linux EC2 build host. The project used a custom Jenkins container image with Node.js and npm for the frontend build.
2. Install Git, Pipeline, GitHub Integration, Docker Pipeline, and Credentials Binding support. Make Docker and the AWS CLI available to the job.
3. Configure the GitHub and Docker Hub credentials used by the job. Give the Jenkins role the AWS permissions needed to publish to S3, invalidate CloudFront, and deploy via Systems Manager.
4. Configure the pipeline job for this repository and verify that the GitHub webhook triggers it on push.
5. Set the Vite API base URL to the deployed API endpoint before building. Use the application secret ARN for deployment and ensure the EC2 application role can retrieve the secret at runtime.

![Pipeline stages](../screenshots/pipeline-flow.png)

The frontend stage installs dependencies, builds the static site, uploads the build to S3, and invalidates CloudFront. The backend stage builds and publishes the Docker image, then invokes Systems Manager to replace the running API container on the application instances.

## Verify the deployment

- Open the CloudFront distribution URL and confirm that the dashboard loads and can read or create a task through the API.
- Check that the load balancer targets are healthy and confirm that PostgreSQL is reachable from the API.
- Confirm the Systems Manager command completed successfully. Inspect its output for any failed instance invocations.
- Confirm CloudWatch receives the expected logs and metrics, and review the configured alarms and SNS subscriptions.

Run the following on an application instance to check the container and deployment logs:

```bash
curl -fsS http://localhost:3000/health
docker ps
docker logs cloudtask-pro
sudo tail -n 100 /var/log/deploy-backend.log
```

If Jenkins runs in Docker, use `docker logs jenkins` on the Jenkins host to inspect server logs.

## Clean up

From the same Terraform environment and AWS account, review the resources scheduled for deletion before applying the destroy plan. Deleting the database can remove project data.

```bash
terraform plan -destroy -out=destroy.tfplan
terraform apply destroy.tfplan
```

Verify that the EC2, load balancing, RDS, CloudFront, and S3 resources were removed. On any retained hosts, stop and remove the project containers and images you no longer need.

