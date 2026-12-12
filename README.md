# NTI DevOps GP — Task 2: AWS infrastructure

Task 2 deploys the application platform in AWS with private application instances, a PostgreSQL database, a container registry, and HTTPS access through an Application Load Balancer.

## Architecture

![Deployment architecture](screenshots/architecture.png)

The ALB is the public application entry point. It forwards HTTPS traffic to EC2 application instances in private subnets. NGINX on each instance proxies requests to the application container bound to loopback. Amazon RDS PostgreSQL runs in private subnets.

## Main resources

| Resource | Configuration |
|---|---|
| VPC | `nti-task2-vpc`, CIDR `10.0.0.0/16` |
| Public subnets | `10.0.1.0/24` in `eu-north-1a`; `10.0.2.0/24` in `eu-north-1b` |
| Private subnets | `10.0.11.0/24` in `eu-north-1a`; `10.0.12.0/24` in `eu-north-1b` |
| NAT Gateway | Provides outbound internet access for private subnets |
| ECR | Private repository for the application image |
| RDS | PostgreSQL, private access, port `5432` |
| Application Load Balancer | Internet-facing; HTTPS listener on port `443` |
| Auto Scaling group | Two application instances across two Availability Zones |

The ALB security group accepts public web traffic. The application security group accepts traffic from the ALB. The database security group accepts PostgreSQL connections from the application security group.

## Application traffic

The ALB uses the HTTPS target group `nti-task2-app-https-tg`. It forwards HTTPS traffic to NGINX on the EC2 instances. NGINX proxies to the Docker container on `127.0.0.1:3000`.

The `/healthz` endpoint checks the application process. The `/db-check` endpoint validates database connectivity.

## Evidence

![VPC](screenshots/vpc.png)

![Subnets](screenshots/subnets.png)

![Internet Gateway](screenshots/getway.png)

![RDS subnet group](screenshots/db-subnet-group.png)

![Security groups](screenshots/policy.png)

![ECR repository](screenshots/ecr.png)

![HTTPS validation](screenshots/https-validation.png)

![Target group health](screenshots/target-group-health.png)

## Security and secrets

Application instances and the database have no public IP addresses. Secrets Manager stores the database credentials. The EC2 role uses Systems Manager, read-only ECR access, and the permissions needed to retrieve the application secret. Secret values are not committed to the repository.

## End-to-end validation

The public ALB DNS name was used to validate `/`, `/healthz`, and `/db-check` over HTTPS. Plain HTTP redirects to HTTPS. Application instances are registered in the HTTPS target group.

## Operations

AWS resources may incur charges while running. Review [`DEPLOYMENT_GUIDE.md`](DEPLOYMENT_GUIDE.md) for setup details and the teardown order. Retain the final RDS snapshot if backup evidence is required.