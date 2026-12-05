```markdown
# NTI DevOps GP - Deployment Guide

## Task 1: Local Docker Deployment

This guide explains how to run and test the Flask application with PostgreSQL locally using Docker Compose.

## 1. Prerequisites

- Git
- Docker Desktop
- Docker Compose

Verify the installation:

```powershell
git --version
docker --version
docker compose version
```

## 2. Clone the Repository

```powershell
git clone https://github.com/doaa2666/NTI-DevOps-GP.git
cd NTI-DevOps-GP
git checkout task-1
```

## 3. Environment Configuration

Create the local `.env` file:

```powershell
Copy-Item .env.example .env
```

The application uses the following environment variables:

```env
PORT=3000
DB_HOST=db
DB_PORT=5432
DB_USER=appuser
DB_PASSWORD=change-me
DB_NAME=appdb
```

The `.env` file must not be committed to Git.

Inside Docker Compose, the database host is:

```text
db
```

The value is `db` instead of `localhost` because the application and PostgreSQL run in separate containers.

## 4. Docker Architecture

```text
Client
  |
  | http://localhost:3000
  |
Flask Application Container
  |
  | Docker internal network
  |
PostgreSQL Container
  |
PostgreSQL Persistent Volume
```

The stack contains:

- `app`: Flask application running with Gunicorn.
- `db`: PostgreSQL database.
- `postgres_data`: Persistent PostgreSQL volume.

The application runs with:

```bash
gunicorn --bind 0.0.0.0:3000 --workers 2 app:app
```

Two workers are used because this is a small lab application and two workers are sufficient for local testing.

## 5. Build and Start the Stack

```powershell
docker compose up --build -d
```

Check the running services:

```powershell
docker compose ps
```

Expected result:

```text
app  Up (healthy)
db   Up (healthy)
```

## 6. Application Tests

### Root Endpoint

```powershell
curl.exe http://localhost:3000/
```

Expected response:

```text
Welcome to the Python App!
```

### Application Health Check

```powershell
curl.exe -i http://localhost:3000/healthz
```

Expected response:

```text
HTTP/1.1 200 OK
OK
```

The `/healthz` endpoint confirms that the application process is running.

### Database Health Check

```powershell
curl.exe -i http://localhost:3000/db-check
```

Expected response:

```text
HTTP/1.1 200 OK
DB connection successful
```

The `/db-check` endpoint executes a real query against PostgreSQL.

## 7. Health Check Design Decision

### Container Health Check

The container health check uses:

```text
/healthz
```

The `/healthz` endpoint checks the application process only and does not depend on PostgreSQL.

If PostgreSQL has a short outage, the application container should not immediately be considered unhealthy.

### Database Monitoring

Database connectivity is checked using:

```text
/db-check
```

This endpoint checks the real connection between the Flask application and PostgreSQL.

It returns:

```text
200
```

when the database is reachable, and:

```text
500
```

when the database connection fails.

## 8. Database Failure Test

Stop only the PostgreSQL container:

```powershell
docker compose stop db
```

Test the application health endpoint:

```powershell
curl.exe -i http://localhost:3000/healthz
```

Observed result:

```text
HTTP/1.1 200 OK
OK
```

Test the database endpoint:

```powershell
curl.exe -i http://localhost:3000/db-check
```

Observed result:

```text
HTTP/1.1 500 INTERNAL SERVER ERROR
Database connection failed
```

This proves that:

- The Flask application remains running.
- `/healthz` remains healthy.
- `/db-check` detects the database failure.
- The application does not need to be restarted.

Start PostgreSQL again:

```powershell
docker compose start db
```

Check the service status:

```powershell
docker compose ps
```

Test the database connection again:

```powershell
curl.exe -i http://localhost:3000/db-check
```

Expected result:

```text
HTTP/1.1 200 OK
DB connection successful
```

## 9. Database Persistence Test

Create a test table and insert a test record:

```powershell
docker compose exec -T db psql -U appuser -d appdb -c "CREATE TABLE IF NOT EXISTS persistence_test (id SERIAL PRIMARY KEY, message TEXT NOT NULL); INSERT INTO persistence_test (message) VALUES ('Task 1 persistence test');"
```

Read the test record:

```powershell
docker compose exec -T db psql -U appuser -d appdb -c "SELECT * FROM persistence_test;"
```

Expected result:

```text
1 | Task 1 persistence test
```

Stop and remove the containers:

```powershell
docker compose down
```

Start the stack again:

```powershell
docker compose up -d
```

Read the record again:

```powershell
docker compose exec -T db psql -U appuser -d appdb -c "SELECT * FROM persistence_test;"
```

The record remains available after recreating the containers:

```text
1 | Task 1 persistence test
```

This proves that the PostgreSQL volume preserves database data.

## 10. Important Volume Warning

The following command removes the PostgreSQL volume and deletes the database data:

```powershell
docker compose down -v
```

To preserve the database data, use:

```powershell
docker compose down
```

## 11. Stop the Application

```powershell
docker compose down
```

The named PostgreSQL volume remains available.

## 12. Security Notes

- The real `.env` file is not committed to Git.
- Database credentials are provided through environment variables.
- The `.env` file is included in `.gitignore`.
- The `.env` file is excluded from the Docker build context.
- The application container runs with a non-root user.
- The application uses Gunicorn instead of Flask's development server.
```
---

# Task 2: AWS Infrastructure Deployment

## Overview

The goal of this task was to build a secure, scalable, and highly available AWS infrastructure capable of hosting the Flask application.

The infrastructure was provisioned manually using the AWS Management Console to understand how each AWS service works and how the different components integrate to build a secure and highly available environment.
The deployed environment provides:

- High availability across multiple Availability Zones.
- Automatic instance replacement using Auto Scaling.
- Secure network isolation using public and private subnets.
- HTTPS access through an Application Load Balancer.
- Secure secrets management using AWS Secrets Manager.
- Secure administration using AWS Systems Manager (SSM).

## AWS Services Used

The infrastructure includes the following AWS services:

- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- IAM Roles
- Launch Template
- Auto Scaling Group
- Application Load Balancer
- Target Group
- EC2 Instances
- AWS Secrets Manager
- AWS Systems Manager
- Amazon ECR

## Architecture Diagram

The following diagram illustrates the overall AWS architecture used to deploy the application.

![Architecture Diagram](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/architecture.png?raw=true)

## Virtual Private Cloud (VPC)

A dedicated Virtual Private Cloud (VPC) was created to isolate all project resources from other AWS environments.

![VPC Overview](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/vpc.png?raw=true)

## Public and Private Subnets

To improve availability and security, the infrastructure was distributed across multiple Availability Zones.

- Public subnets host the Application Load Balancer.
- Private subnets host the EC2 application instances.

![Subnets](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/subnets.png?raw=true)

## Internet Gateway

An Internet Gateway was attached to the VPC to provide internet connectivity for resources deployed in the public subnets.

![Internet Gateway](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/getway.png?raw=true)

## Amazon RDS (PostgreSQL)

Amazon RDS PostgreSQL was provisioned to provide a managed and persistent database service for the application.

Using Amazon RDS eliminates the need to manage database installation, patching, backups, and recovery manually.
![Amazon RDS](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/database.png?raw=true)
## DB Subnet Group

A dedicated DB Subnet Group was created using private subnets to ensure that the PostgreSQL database is not directly accessible from the Internet.

![DB Subnet Group](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/db-subnet-group.png?raw=true)

## Amazon Elastic Container Registry (ECR)

The Docker image was pushed successfully to Amazon Elastic Container Registry (ECR).

The application instances pull the image directly from the private ECR repository during deployment.

![Amazon ECR](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/ecr.png?raw=true)

## AWS Secrets Manager

AWS Secrets Manager was used to securely store the database credentials.

Instead of storing sensitive information inside the application or source code, the EC2 instances retrieve the required secrets securely at runtime using the attached IAM Role.

This approach improves security by preventing credentials from being exposed in the repository or configuration files.

---

## IAM Role

An IAM Role was attached to the EC2 instances to grant temporary permissions without using AWS access keys.

The role allows the instances to:

- Retrieve secrets from AWS Secrets Manager.
- Pull Docker images from Amazon ECR.
- Register with AWS Systems Manager (SSM).

This follows AWS security best practices by using temporary credentials instead of static keys.

---

## Launch Template

A Launch Template was created to standardize the EC2 instance configuration.

The template defines:

- Amazon Linux AMI
- Instance type
- IAM Instance Profile
- Security Groups
- User Data bootstrap script

Using a Launch Template ensures that every new instance launched by the Auto Scaling Group has the same configuration.

---

## Security Groups

Security Groups were configured following the principle of least privilege.

The rules allow:

- HTTPS traffic to the Application Load Balancer.
- Traffic from the Load Balancer to the application instances.
- Database access only from the application instances.

Direct public access to the EC2 instances and the database is not allowed.

---

## Systems Manager (SSM)

AWS Systems Manager Session Manager was used to access EC2 instances securely without opening SSH to the Internet.

This eliminates the need for public SSH access and reduces the attack surface while simplifying server administration.

## Auto Scaling Group

The application instances are managed by an Auto Scaling Group deployed across multiple Availability Zones.

The Auto Scaling Group automatically replaces unhealthy instances and maintains the desired number of running application servers.

---

## Application Load Balancer

An internet-facing Application Load Balancer distributes incoming HTTPS traffic across the healthy EC2 instances.

This improves both availability and scalability while providing a single entry point for client requests.

---

## Target Group

The Target Group performs health checks using the application's `/healthz` endpoint.

Only healthy EC2 instances receive production traffic from the load balancer.

# Task 3: Configuration and Deployment with Ansible

## Overview

In this task, Ansible was used to automate the configuration and deployment of the application on AWS EC2 instances.

The deployment process installs the required software packages, configures Docker and NGINX, retrieves application secrets securely from AWS Secrets Manager, deploys the application container from Amazon Elastic Container Registry (ECR), and prepares the instances to serve traffic behind the Application Load Balancer.

Automation ensures that every newly launched EC2 instance is configured consistently with minimal manual intervention.

---

## Ansible Project Structure

The Ansible project is organized into reusable components to improve maintainability and scalability.

The project contains:

- Inventory
- Playbooks
- Roles
- Templates
- Variables
- Handlers

This modular structure makes it easier to maintain, extend, and reuse the automation code.

---

## Instance Configuration

Fresh EC2 instances are configured automatically using Ansible.

The playbooks perform the following tasks:

- Install Docker
- Install NGINX
- Authenticate with Amazon ECR
- Pull the latest application image
- Create the application environment file
- Start the Docker container
- Configure the NGINX reverse proxy
- Enable and start required services

---

## Secure Secret Management

Sensitive information is not stored inside the repository.

Database credentials are securely retrieved from AWS Secrets Manager during deployment using the IAM Role attached to the EC2 instances.

This approach improves security and prevents credentials from being exposed in source code.

---

## Docker Deployment

The application container is pulled directly from Amazon Elastic Container Registry (ECR).

Docker is used to provide a consistent runtime environment across all EC2 instances.

The container is configured to restart automatically to improve application availability.

---

## NGINX Reverse Proxy

NGINX acts as a reverse proxy in front of the Flask application.

Incoming client requests are forwarded to the Gunicorn application running inside the Docker container.

This architecture improves performance and simplifies HTTPS configuration.

---

## HTTPS Configuration

HTTPS was configured to secure communication between clients and the application.

NGINX serves the application over HTTPS, while all HTTP requests are automatically redirected to HTTPS.

This ensures that all client communication is encrypted.

---

## Deployment Validation

After deployment, several validation steps were performed to verify that the infrastructure and application were functioning correctly.

The following checks were completed successfully:

- Successful Ansible playbook execution.
- Successful communication with EC2 instances using AWS Systems Manager.
- Application accessible through HTTPS.
- Database connectivity verified successfully.
- Healthy instances registered in the Target Group.
- Automatic HTTP to HTTPS redirection confirmed.

### Ansible Playbook Execution

The Ansible playbook completed successfully on the target EC2 instances without any failed tasks.

![Ansible Playbook](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/ansible-playbook.png?raw=true)

### AWS Systems Manager Validation

AWS Systems Manager successfully executed the required association on the EC2 instances, confirming that remote management was functioning correctly.

![SSM Association](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/ssm-association.png?raw=true)
### CloudShell Validation

The deployment was further validated using AWS CloudShell.

The validation included:

- Auto Scaling Group verification
- HTTPS endpoint testing
- Database connectivity verification
- Ansible syntax validation

![CloudShell Validation](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/deployment-validation.png?raw=true)
### HTTPS Validation

The application was successfully accessed through HTTPS.

The validation confirmed that:

- `/healthz` returned **HTTP 200 OK**.
- `/db-check` returned **HTTP 200 OK**.
- HTTP requests were automatically redirected to HTTPS.

![HTTPS Validation](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/https-validation.png?raw=true)
### Target Group Health

The Application Load Balancer Target Group reported all registered EC2 instances as healthy after deployment.

![Target Group Health](https://github.com/doaa2666/NTI-DevOps-GP/blob/task-1/screenshots/target-group-health.png?raw=true)
---

## Benefits of Automation

Using Ansible provides several advantages:

- Automated server configuration.
- Consistent deployments across all instances.
- Secure secret management.
- Reduced manual configuration.
- Faster provisioning of new instances.
- Easier maintenance and future updates.

---

## Conclusion

This project demonstrates a complete DevOps workflow, starting with local containerized application development using Docker Compose, followed by AWS infrastructure provisioning, and finally automated application deployment using Ansible.

The resulting environment is secure, scalable, highly available, and fully reproducible using Infrastructure as Code and configuration management practices.