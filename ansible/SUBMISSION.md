# NTI DevOps Project — Deployment and Operations Notes

## Architecture

The Flask application runs in Docker on Amazon Linux 2023 EC2 instances managed by the `nti-task2-app-asg` Auto Scaling group. The group spans private subnets in `eu-north-1a` and `eu-north-1b` and maintains two instances. An internet-facing Application Load Balancer terminates client TLS and forwards HTTPS to NGINX on port 443 on the instances. NGINX proxies requests to the container bound only to `127.0.0.1:3000`. The application reads its PostgreSQL connection values from a root-only environment file rendered locally on the instance from AWS Secrets Manager. The instance role is used for ECR pulls, secret retrieval, Systems Manager, and read access to the Ansible bundle in the private S3 bucket.

## Security and operations decisions

- The ALB redirects HTTP to HTTPS. The ALB-to-instance hop also uses HTTPS with a per-instance self-signed certificate; client-facing TLS uses the imported ACM certificate.
- The app container listens only on loopback. NGINX is the only application ingress on the instance; the security group permits port 443 from the ALB security group.
- Database credentials are fetched on the EC2 instance and written to `/opt/nti-app/.env` with root-only access. They are not passed to Ansible as facts or command-line values.
- Ansible is applied to future instances using the `AWS-ApplyAnsiblePlaybooks` Systems Manager association, targeted with the propagated tag `NTI-Ansible=enabled`. The playbook archive is stored in a private, encrypted S3 bucket; the EC2 role has read access restricted to the playbook prefix.
- The playbook enables the host firewall and permits HTTPS and SSH. SSH access remains constrained by the instance security group; Systems Manager is the management channel. Docker JSON-file logs are capped at 10 MB per file and three files per container. The Amazon Linux NGINX package already provides daily compressed log rotation with ten retained rotations.

## Verified tests (5 December 2026)

- `ansible-playbook --syntax-check` succeeded for `site.yml` and `state_manager.yml`.
- Controller-driven Ansible configuration completed on the two current instances with `failed=0` and `unreachable=0` before the final hardening changes.
- The Systems Manager association `nti-task3-ansible-asg` executed successfully on `i-0685a8926b3e738fd` and `i-0c8a0d2152296373a` before the final hardening changes.
- ALB `/healthz` returned HTTP 200; `/db-check` returned HTTP 200 with a successful PostgreSQL message; ALB HTTP returned 301 to HTTPS; both targets in `nti-task2-app-https-tg` were Healthy.
- A fresh instance replacement and registration process was previously observed during the lab. Re-test after the State Manager association is confirmed with the final role bundle.

## RDS backup and restore evidence checklist

Before teardown, capture the RDS instance identifier, engine/version, DB subnet/security-group configuration, backup retention period, and latest automated backup timestamp. Create a manual DB snapshot with a name such as `nti-task3-final-YYYYMMDD` and wait until its status is `available`. For a restore exercise, restore that snapshot to a temporary DB instance in the same VPC/private subnets with an appropriately scoped security group, wait for it to become available, then run a connectivity and read-only application validation from a private test host. Record the snapshot ID, restore instance ID, timestamps, and test result. Delete the temporary restored instance after evidence is captured; retain or delete the final snapshot according to the course submission requirement and cost budget.

Do not claim a restore test was completed until the restored DB instance has been tested. Confirm deletion protection and backups before any destructive RDS action.

## Final validation checklist

1. Apply the final Ansible role, run a check-mode and syntax check, then verify on both instances that firewalld is active, the `https` service is allowed, NGINX and the app service are active, and Docker logging options are set.
2. Verify State Manager association execution targets show `Success` for both current instances. Confirm the ASG propagates `NTI-Ansible=enabled` to new instances.
3. Verify the HTTPS target group has two Healthy targets and that ALB `/healthz`, `/db-check`, and HTTP-to-HTTPS redirect behave as recorded above.
4. Capture console/CLI evidence for the ALB listeners and certificates, ASG subnets and target-group attachment, RDS backup/snapshot/restore, ECR image, Secrets Manager secret metadata (never secret contents), and State Manager success.
5. Run `ansible-lint` if available and record/fix any actionable findings. Review the final role for idempotency and ensure no secret values appear in output or uploaded artifacts.

## Teardown checklist

Teardown is intentionally deferred until evidence is captured and the user approves the final destructive cleanup. A typical order is: disable/delete the State Manager association; remove the ASG (and its instances); delete the ALB and listeners; delete target groups; delete NAT gateways and release their Elastic IPs after NAT deletion completes; remove RDS only after the backup/snapshot decision; then clean up ECR images/repository, the private Ansible S3 bucket, imported ACM certificate, security groups, subnets, route tables, internet gateway, and VPC where no dependencies remain. Retain any final RDS snapshot required by the course. Verify billing-sensitive resources are gone afterward.
