# NTI DevOps GP - Python Web App Deployment

This project demonstrates a complete DevOps workflow for deploying a Flask application with PostgreSQL.

The project covers containerization, CI automation, AWS infrastructure deployment, and automated configuration using Ansible.

---

## Project Overview

The project includes:

- Docker containerization and local deployment
- PostgreSQL database integration
- CI pipeline using GitHub Actions
- AWS infrastructure deployment
- Auto Scaling Group and Application Load Balancer
- Secure secrets management using AWS Secrets Manager
- Automated server configuration and deployment using Ansible

---

## Documentation

Complete implementation details, architecture diagrams, screenshots, and deployment steps are available in:

[DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)

---

## Project Structure

```text
.
├── ansible/
├── screenshots/
├── .github/workflows/
├── Dockerfile
├── docker-compose.yml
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