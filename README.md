# Backend Deployment Assessment

## Project
Deployment of the MuchToDo Go REST API using Terraform, AWS EC2, Docker, Docker Compose and MongoDB.

## AWS Architecture
- Region: eu-west-1
- VPC CIDR: 10.0.0.0/16
- Two public and two private subnets across two Availability Zones.
- Internet Gateway and NAT Gateway.
- Bastion host in a public subnet.
- Backend and MongoDB EC2 instances in private subnets.
- Application Load Balancer in public subnets.
- Backend application port: 8080.
- ALB listener: HTTP port 80.
- Target group health check: /health.

## Repository Structure
- terraform/ - Terraform infrastructure configuration and user-data scripts.
- cmd/ and internal/ - Go application source code.
- Dockerfile - Multi-stage backend image.
- docker-compose.yml - Backend and MongoDB services.
- evidence/ - Deployment verification evidence.

## Prerequisites
- AWS CLI configured with appropriate permissions.
- Terraform.
- Docker and Docker Compose.
- EC2 SSH key pair.

## Provision Infrastructure
From the terraform directory, run:
- terraform init
- terraform validate
- terraform plan
- terraform apply

Create your own terraform.tfvars using terraform.tfvars.example as a reference. Do not commit credentials or secrets.

## Build and Run Locally
Create a local .env file from .env.example and configure the required values.

From the project root, run:
- docker compose build
- docker compose up -d
- docker compose ps

## Deployment Verification

The AWS infrastructure was provisioned successfully using Terraform.

The Go backend was built into a Docker image and deployed on the private backend EC2 instance. The backend successfully connected to the MongoDB instance.

The public Application Load Balancer health endpoint was tested successfully.

Endpoint:
http://banks-assess-1-alb-1666701042.eu-west-1.elb.amazonaws.com/health

HTTP status: 200 OK

Response:
{"cache":"disabled","database":"ok"}

This confirms that the deployed backend is responding and its database connection is healthy.

Verification evidence is stored in evidence/health-check.txt.

## Cleanup
To remove the provisioned AWS resources, run terraform destroy from the terraform directory. Review the resources before confirming destruction.

## Security
- Do not commit .env files containing secrets.
- Do not commit real terraform.tfvars files.
- Do not commit private SSH keys or AWS credentials.
- Terraform state files are excluded from Git because they may contain sensitive information.
