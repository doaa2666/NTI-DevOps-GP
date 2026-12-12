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
├── Dockerfile
├── docker-compose.yml
├── DEPLOYMENT_GUIDE.md
└── README.md
```

## Task 1: local Docker deployment

### Docker image

The `Dockerfile` uses a slim Python image, installs the application dependencies, runs Gunicorn, and creates a non-root runtime user. The production container command is:

```bash
gunicorn --bind 0.0.0.0:3000 --workers 2 app:app
```

Two workers are sufficient for this small lab application and provide better behavior than the Flask development server.

### Docker Compose stack

The stack contains:

- `app`: Flask application on port `3000`.
- `db`: PostgreSQL.
- `postgres_data`: named persistent volume.
- Health checks for both services.
- A private Docker network between the application and database.

Start the stack:

```powershell
docker compose up --build -d
```

Check the services:

```powershell
docker compose ps
```

Expected state:

```text
app  Up (healthy)
db   Up (healthy)
```

### Local validation

```powershell
curl.exe -i http://localhost:3000/
curl.exe -i http://localhost:3000/healthz
curl.exe -i http://localhost:3000/db-check
```

The local deployment guide contains the complete command sequence and expected output:

[Read DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md)

### Database failure behavior

The application health check intentionally does not depend on PostgreSQL. This prevents a short database outage from making every application instance fail its process health check.

```powershell
docker compose stop db
curl.exe -i http://localhost:3000/healthz
curl.exe -i http://localhost:3000/db-check
```

Observed behavior:

```text
/healthz   -> HTTP 200 OK
/db-check  -> HTTP 500 Database connection failed
```

After PostgreSQL is started again, `/db-check` returns HTTP 200 without restarting the application.

![Local Docker validation](screenshots/deployment-validation.png)

### Persistent data

A test record was written to PostgreSQL, the containers were removed with `docker compose down`, and the stack was started again. The record remained available because the named volume was preserved.

Do not use `docker compose down -v` when the data must be preserved.

![Database persistence](screenshots/database.png)

## Continuous integration

GitHub Actions is defined in `.github/workflows/ci.yml`. The workflow runs on pushes and pull requests and performs:

1. Python dependency installation.
2. Ruff linting.
3. Docker image build.

![GitHub repository](screenshots/رييبو.png)

## Task 2: AWS infrastructure

The AWS infrastructure was created in the AWS Management Console in account `446272719327` and region `eu-north-1`.

### VPC and subnets

| Resource | Name | Configuration |
|---|---|---|
| VPC | `nti-task2-vpc` | `10.0.0.0/16` |
| Public subnet 1 | `nti-public-1` | `10.0.1.0/24`, `eu-north-1a` |
| Public subnet 2 | `nti-public-2` | `10.0.2.0/24`, `eu-north-1b` |
| Private subnet 1 | `nti-private-1` | `10.0.11.0/24`, `eu-north-1a` |
| Private subnet 2 | `nti-private-2` | `10.0.12.0/24`, `eu-north-1b` |
| Internet Gateway | `nti-task2-igw` | Attached to the VPC |
| NAT Gateway | `nti-task2-nat` | Public NAT in `nti-public-1` |

![VPC](screenshots/vpc.png)

![Subnets](screenshots/subnets.png)

![Internet Gateway](screenshots/getway.png)

![RDS subnet group](screenshots/db-subnet-group.png)

The public route table sends internet traffic to the Internet Gateway. The private route table sends outbound internet traffic to the NAT Gateway. No inbound internet route exists for the private subnets.

### Security groups

| Security group | Allowed traffic |
|---|---|
| `nti-task2-alb-sg` | HTTP 80 and HTTPS 443 from the internet |
| `nti-task2-app-sg` | Application traffic from the ALB security group |
| `nti-task2-db-sg` | PostgreSQL 5432 from the application security group |

![Security policy](screenshots/policy.png)

### Amazon ECR

The Docker image is stored in the private ECR repository:

```text
446272719327.dkr.ecr.eu-north-1.amazonaws.com/nti-devops-gp:task-1
```

![ECR repository](screenshots/ecr.png)

### Amazon RDS PostgreSQL

The database is hosted by Amazon RDS instead of a self-managed database container because RDS provides managed storage, backups, maintenance, and failure handling. The database is private and is placed in a DB subnet group containing both private subnets.

```text
DB identifier: nti-task2-postgres
Engine: PostgreSQL
Class: db.t3.micro
Port: 5432
Public access: No
Status during validation: Available
```

![RDS database](screenshots/database.png)

### Secrets Manager and IAM

The database connection secret is stored as:

```text
nti/task2/postgres
```

The EC2 role can read the required secret without granting unrestricted Secrets Manager permissions. Secret values are not included in this README or in Git history.

The EC2 role also includes:

- `AmazonSSMManagedInstanceCore`.
- `AmazonEC2ContainerRegistryReadOnly`.
- A least-privilege policy for reading the application secret.

### Launch Template and Auto Scaling

The launch template is:

```text
nti-task2-app-template
```

The Auto Scaling group is:

```text
nti-task2-app-asg
```

Its final capacity settings are:

```text
Desired capacity: 2
Minimum capacity: 2
Maximum capacity: 2
```

The instances run in the two private subnets and are registered with the HTTPS target group.

### Application Load Balancer and HTTPS

The internet-facing ALB is:

```text
nti-task2-alb
```

The HTTPS target group is:

```text
nti-task2-app-https-tg
```

It uses HTTPS on port `443` from the ALB to NGINX on the instances. NGINX proxies the request to the container on `127.0.0.1:3000`.

![HTTPS validation](screenshots/https-validation.png)

![Target group health](screenshots/target-group-health.png)

## Task 3: Ansible and Systems Manager

Ansible is delivered through AWS Systems Manager State Manager. The association is:

```text
nti-task3-ansible-asg
```

It targets instances with:

```text
tag:NTI-Ansible = enabled
```

The association uses the AWS document:

```text
AWS-ApplyAnsiblePlaybooks
```

The playbook bundle is stored in a private S3 bucket and includes `state_manager.yml`.

![SSM association](screenshots/ssm-association.png)

![Ansible playbook](screenshots/ansible-playbook.png)

The latest association execution was successful on both application instances:

```text
Status: Success
Detailed status: Success
Resource status: Success:2
```

### Instance validation

The following checks succeeded on both application instances:

```text
nginx: active
docker: active
nti-app: active
firewalld: running
nti-app container: Up
HTTPS /healthz: 200
HTTPS /db-check: 200
```

### NGINX and TLS

NGINX performs the following functions:

- Listens on HTTPS port `443`.
- Uses TLS 1.2 and TLS 1.3.
- Redirects plain HTTP to HTTPS.
- Adds HSTS and security headers.
- Proxies requests to the loopback-only Docker binding.

The private key is stored on the instance with restricted permissions. The certificate and NGINX configuration are created by the Ansible role.

### Task 3 evidence

#### State Manager association success

![State Manager success](screenshots/31-state-manager-success.png)

#### State Manager execution history

![State Manager execution history](screenshots/32-state-manager-execution-history.png)

#### Ansible instance validation

![Ansible instance validation](screenshots/33-ansible-instance-validation.png)

#### RDS final snapshot

![RDS final snapshot](screenshots/34-rds-final-snapshot-available.png)

## End-to-end validation

The final ALB DNS name was:

```text
nti-task2-alb-179767565.eu-north-1.elb.amazonaws.com
```

### HTTPS health check

```powershell
curl.exe -k -i https://nti-task2-alb-179767565.eu-north-1.elb.amazonaws.com/healthz
```

Result:

```text
HTTP/1.1 200 OK
OK
```

### HTTPS database check

```powershell
curl.exe -k -i https://nti-task2-alb-179767565.eu-north-1.elb.amazonaws.com/db-check
```

Result:

```text
HTTP/1.1 200 OK
DB connection successful
```

### Root endpoint

```powershell
curl.exe -k -i https://nti-task2-alb-179767565.eu-north-1.elb.amazonaws.com/
```

Result:

```text
HTTP/1.1 200 OK
Welcome to the Python App!
```

### HTTP to HTTPS redirect

```powershell
curl.exe -i http://nti-task2-alb-179767565.eu-north-1.elb.amazonaws.com/healthz
```

Result:

```text
HTTP/1.1 301 Moved Permanently
Location: https://nti-task2-alb-179767565.eu-north-1.elb.amazonaws.com:443/healthz
```

![Deployment validation](screenshots/deployment-validation.png)

## RDS backup evidence

A manual RDS snapshot was created and became available:

```text
Snapshot: nti-task3-final-20261212
Source DB: nti-task2-postgres
Type: manual
Engine: PostgreSQL
Status: Available
```

A restore test was not performed in this lab session. The snapshot is the recorded backup evidence.

## Design decisions

### Why Docker Compose locally

Docker Compose starts the Flask application and PostgreSQL with one command. The named volume keeps database data after container recreation.

### Why `/healthz` is the process health check

`/healthz` checks whether the application process is alive. It does not depend on PostgreSQL. This prevents a short database outage from causing every application instance to be removed by the load balancer.

`/db-check` is used for database monitoring and validation because it executes a real PostgreSQL query.

### Why RDS

RDS provides managed PostgreSQL storage and backup features. It also keeps the database private while the application connects through the VPC security groups.

### Why private application instances

Only the ALB is public. The EC2 instances receive outbound access through the NAT Gateway and accept application traffic only from the ALB security group.

### Why SSM instead of SSH

Systems Manager provides administrative access without opening SSH to the internet and supports State Manager automation for future instances.

### Why NGINX between the ALB and Docker

The ALB handles public access and distributes traffic. NGINX terminates the encrypted instance-side connection and forwards traffic to the application container on loopback.

## Teardown

AWS resources can continue to consume credits while they are running. After submission and after all evidence is approved, remove resources in dependency order:

1. Disable or delete the State Manager association.
2. Remove the Auto Scaling group and its EC2 instances.
3. Delete the ALB listeners and load balancer.
4. Delete the target groups.
5. Delete the NAT Gateway.
6. Release the Elastic IP after NAT deletion completes.
7. Decide whether to retain the final RDS snapshot.
8. Delete the RDS instance after the snapshot decision.
9. Delete the ECR repository and images.
10. Delete the Secrets Manager secret.
11. Delete security groups, route tables, subnets, the Internet Gateway, and the VPC after dependencies are removed.

Do not delete the final RDS snapshot if the course requires backup evidence.

## Additional console evidence

The following screenshots are also stored in the repository. They are included here so GitHub renders every uploaded image instead of leaving the files disconnected from the documentation.

### AWS console screenshots

![Console screenshot 2026-12-04 163840](screenshots/Screenshot%202026-12-04%20163840.png)

![Console screenshot 2026-12-04 164015](screenshots/Screenshot%202026-12-04%20164015.png)

![Console screenshot 2026-12-04 164156](screenshots/Screenshot%202026-12-04%20164156.png)

![Console screenshot 2026-12-04 164540](screenshots/Screenshot%202026-12-04%20164540.png)

![Console screenshot 2026-12-04 165158](screenshots/Screenshot%202026-12-04%20165158.png)

![Console screenshot 2026-12-04 171752](screenshots/Screenshot%202026-12-04%20171752.png)

![Console screenshot 2026-12-04 174931](screenshots/Screenshot%202026-12-04%20174931.png)

![Console screenshot 2026-12-04 185730](screenshots/Screenshot%202026-12-04%20185730.png)

![Console screenshot 2026-12-04 190259](screenshots/Screenshot%202026-12-04%20190259.png)

![Console screenshot 2026-12-04 191357](screenshots/Screenshot%202026-12-04%20191357.png)

![Console screenshot 2026-12-04 193154](screenshots/Screenshot%202026-12-04%20193154.png)

![Console screenshot 2026-12-05 101825](screenshots/Screenshot%202026-12-05%20101825.png)

![Console screenshot 2026-12-05 101838](screenshots/Screenshot%202026-12-05%20101838.png)

![Console screenshot 2026-12-05 103657](screenshots/Screenshot%202026-12-05%20103657.png)

![Console screenshot 2026-12-05 103736](screenshots/Screenshot%202026-12-05%20103736.png)

![Console screenshot 2026-12-05 110152](screenshots/Screenshot%202026-12-05%20110152.png)

![Console screenshot 2026-12-05 110238](screenshots/Screenshot%202026-12-05%20110238.png)

![Console screenshot 2026-12-05 110926](screenshots/Screenshot%202026-12-05%20110926.png)

![Console screenshot 2026-12-05 111556](screenshots/Screenshot%202026-12-05%20111556.png)

![Console screenshot 2026-12-05 115755](screenshots/Screenshot%202026-12-05%20115755.png)

![Console screenshot 2026-12-05 121331](screenshots/Screenshot%202026-12-05%20121331.png)

![Console screenshot 2026-12-05 132559](screenshots/Screenshot%202026-12-05%20132559.png)

## Named evidence images

![VPC](screenshots/vpc.png)

![Subnets](screenshots/subnets.png)

![Internet Gateway](screenshots/getway.png)

![Database](screenshots/database.png)

![ECR](screenshots/ecr.png)

![Target group](screenshots/target.png)

![Target group health](screenshots/target-group-health.png)

![HTTPS validation](screenshots/https-validation.png)

![Deployment validation](screenshots/deployment-validation.png)

![SSM association](screenshots/ssm-association.png)

![Ansible playbook](screenshots/ansible-playbook.png)