# NTI DevOps GP

A complete DevOps deployment project for a Python Flask application with PostgreSQL. The project covers local containerization, CI validation, AWS infrastructure, HTTPS, NGINX, Auto Scaling, Secrets Manager, RDS, and Ansible-based server configuration.

> All screenshots are stored in [`screenshots/`](screenshots/). Secret values, passwords, access keys, and private keys are intentionally excluded from this repository.

## Architecture

![Deployment architecture](screenshots/architecture.png)

The final request path is:

```text
User
  |
  | HTTPS 443
  v
Application Load Balancer
  |
  | HTTPS 443
  v
EC2 instances in private subnets
  |
  | NGINX reverse proxy
  v
Docker container on 127.0.0.1:3000
  |
  | PostgreSQL 5432
  v
Amazon RDS PostgreSQL in private subnets
```

The Auto Scaling group runs two application instances in two Availability Zones. The ALB is the only public application entry point. The EC2 instances and RDS database do not have public IP addresses.

## Project objectives

| Task | Result |
|---|---|
| Task 1 | Flask and PostgreSQL run locally with Docker Compose, persistence, health checks, and GitHub Actions CI. |
| Task 2 | AWS VPC, private/public subnets, NAT Gateway, RDS, ECR, Secrets Manager, ALB, HTTPS target group, and Auto Scaling are configured. |
| Task 3 | Ansible is delivered through AWS Systems Manager State Manager. NGINX, Docker, the application service, TLS, firewall, and runtime validation are configured on the EC2 instances. |

## Application

The supplied application contains these endpoints:

| Endpoint | Purpose | Expected result |
|---|---|---|
| `/` | Application response | `Welcome to the Python App!` |
| `/healthz` | Process health check | HTTP `200` while the Flask process is running |
| `/db-check` | PostgreSQL connectivity check | HTTP `200` when PostgreSQL is reachable; HTTP `500` when it is unavailable |

The application reads its configuration from environment variables:

```text
PORT
DB_HOST
DB_PORT
DB_USER
DB_PASSWORD
DB_NAME
```

## Repository structure

```text
.
├── .github/workflows/ci.yml
├── ansible/
│   ├── ansible.cfg
│   ├── inventory.ini
│   ├── requirements.yml
│   ├── site.yml
│   ├── state_manager.yml
│   ├── README.md
│   └── SUBMISSION.md
├── screenshots/
├── app.py
├── db.py
├── requirements.txt
└── DEPLOYMENT_GUIDE.md

Tasks Completed
Task 1 - Docker Deployment
Implemented local containerized deployment:
- Flask application containerized using Docker
- PostgreSQL container added using Docker Compose
- Application configuration managed using environment variables
- Health checks implemented:
  - /healthz
  - /db-check
- Database persistence configured using Docker volumes
- CI pipeline configured using GitHub Actions
Task 2 - AWS Infrastructure
Implemented a secure and highly available AWS environment:
- Amazon VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- EC2 Instances
- Auto Scaling Group
- Application Load Balancer
- Target Group
- Amazon ECR
- Amazon RDS PostgreSQL
- AWS Secrets Manager
- AWS Systems Manager (SSM)
The infrastructure provides:
- High availability across multiple Availability Zones
- Secure network isolation
- HTTPS access through the Load Balancer
- Secure secret management
Task 3 - Ansible Deployment
Implemented automated configuration and deployment using Ansible:
- Reusable Ansible roles
- Automated Docker installation and configuration
- Application deployment from Amazon ECR
- NGINX reverse proxy configuration
- HTTPS/TLS configuration
- Secrets retrieval from AWS Secrets Manager
- Automated service management
- Deployment validation
Technologies Used
- Python Flask
- PostgreSQL
- Docker
- Docker Compose
- GitHub Actions
- AWS EC2
- AWS ALB
- AWS Auto Scaling
- AWS RDS
- AWS ECR
- AWS Secrets Manager
- AWS Systems Manager
- NGINX
- Ansible
Author
NTI DevOps GP Project

بعد ما تحطيها:

نفذي:

```powershell
git add README.md
git commit -m "Update README with project overview and documentation link"
git push origin refs/heads/task-1