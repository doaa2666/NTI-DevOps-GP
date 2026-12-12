# NTI DevOps GP — Task 3: Ansible and Systems Manager

Task 3 configures the EC2 application instances with Ansible delivered through AWS Systems Manager State Manager. The configuration installs and manages NGINX, Docker, the application service, TLS, and host firewall rules.

## Deployment method

The State Manager association is `nti-task3-ansible-asg`. It targets instances tagged `NTI-Ansible=enabled` and uses the AWS document `AWS-ApplyAnsiblePlaybooks`. The playbook bundle is stored in a private S3 bucket and includes `state_manager.yml`.

The association lets tagged instances receive the configuration without opening SSH to the internet. Newly launched instances matching the target tag can receive the same managed configuration.

## Managed services

- NGINX serves HTTPS on port `443` and redirects HTTP to HTTPS.
- NGINX proxies requests to the application container on `127.0.0.1:3000`.
- Docker runs the application container as a managed service.
- `firewalld` provides host-level firewall rules.
- Systems Manager provides the management path for the instances.
- Database credentials are retrieved from the AWS secret store at runtime and are not stored in the repository.

## Validation results

The latest State Manager association execution succeeded on both application instances.

```text
Status: Success
Detailed status: Success
Resource status: Success:2
```

Both instances passed these checks:

```text
nginx: active
docker: active
nti-app: active
firewalld: running
nti-app container: Up
HTTPS /healthz: 200
HTTPS /db-check: 200
```

The public application endpoint was also checked through the ALB over HTTPS. `/healthz` and `/db-check` returned HTTP 200.

## Task 3 evidence

![State Manager association success](screenshots/31-state-manager-success.png)

![State Manager execution history](screenshots/32-state-manager-execution-history.png)

![Ansible instance validation](screenshots/33-ansible-instance-validation.png)

![RDS final snapshot](screenshots/34-rds-final-snapshot-available.png)

## Ansible files

The Ansible configuration and playbooks are maintained in the repository's `ansible/` directory. See [`ansible/README.md`](ansible/README.md) and [`ansible/SUBMISSION.md`](ansible/SUBMISSION.md) for the playbook and submission details.

## Backup evidence

The final manual RDS snapshot is `nti-task3-final-20261212`. Its status was `Available`. A restore test was not performed during this lab session.

## Operations

See [`DEPLOYMENT_GUIDE.md`](DEPLOYMENT_GUIDE.md) for deployment and teardown instructions. Keep the final database snapshot if it is required for submission evidence.