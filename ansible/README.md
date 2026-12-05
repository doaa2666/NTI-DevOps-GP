# NTI DevOps Task 3 - Ansible (initial implementation)

This Ansible role configures an Amazon Linux 2023 app instance with NGINX, a per-instance self-signed TLS certificate, a loopback-only Docker binding, and a systemd-managed Flask container. A root-owned script runs on the EC2 instance to fetch the database secret from Secrets Manager and render `/opt/nti-app/.env` with mode `0600`; the secret is not returned to the Ansible controller or included in module arguments transferred through S3.

The initial NGINX HTTP listener is in **proxy compatibility mode**. This keeps the existing ALB HTTP:80 target group health check working while the new HTTPS:443 target group is prepared. Do not switch it to redirect mode until the ALB HTTPS listener and ASG use the new HTTPS target group.

## Current lab values

The defaults use region `eu-north-1`, account `446272719327`, ECR repository `nti-devops-gp`, image tag `task-1`, and secret `nti/task2/postgres`. The SSM transfer bucket is `nti-ansible-ssm-446272719327-eu-north-1`. The sample inventory contains the previous app instance IDs; update the test host ID whenever Auto Scaling replaces an instance.

## Safe rollout

1. Keep the existing HTTP:80 target group attached and keep the ALB HTTPS listener weight at 100% for the old group and 0% for the new HTTPS group.
2. Configure one currently running instance with this role in compatibility mode. Confirm `/healthz` returns 200 on local HTTP and HTTPS and `/db-check` succeeds.
3. Register that configured instance on the new HTTPS:443 target group. Associate the new target group with the ASG so replacements are registered automatically. Wait until the HTTPS target is Healthy.
4. Configure the second instance in compatibility mode and confirm it becomes Healthy in the HTTPS target group.
5. Change the ALB HTTPS listener to forward only to the HTTPS target group. Test HTTPS externally.
6. Once stable, remove the old HTTP:80 target group from the ASG and switch the NGINX variable `nginx_http_mode` to `redirect` on all instances. The external ALB HTTP:80 listener already issues an HTTP_301 redirect to HTTPS.
7. Create a Systems Manager State Manager association with `AWS-ApplyAnsiblePlaybooks`, targeting a propagated ASG tag, so future instances receive the playbook. The EC2 instance profile must have tightly scoped access to the playbook S3 object.

For AWS Systems Manager State Manager, use `state_manager.yml`, which runs the role locally on each managed EC2 instance. Keep `site.yml` for CloudShell controller-driven runs through the SSM connection plugin and `inventory.ini`.

The current role is an initial Task 3 slice, not the complete submission. Still required: log rotation, host firewall and server hardening; document RDS backup/restore evidence; run Ansible lint and check-mode; complete deployment guide and design decisions; and tear down AWS resources at the end.

## Security notes

Do not commit database secrets or private keys. The self-signed instance certificate is for the encrypted ALB-to-instance hop; clients use the ALB certificate. The `amazon.aws.aws_ssm` connection plugin uses S3 to transfer Ansible modules. Keep the transfer bucket private, versioning disabled, and access narrowly scoped. Never pass secret values as Ansible arguments, facts, templates, or debug output.
