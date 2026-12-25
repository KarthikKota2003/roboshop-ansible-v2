# RoboShop Ansible v2

Ansible automation that provisions AWS infrastructure and configures the RoboShop microservices e-commerce application.

![Architecture](roboshop_architecture.png)

## Components

| Component | Stack | What the role does |
|---|---|---|
| frontend | Nginx 1.26 | Deploys static content and a reverse proxy to the backend APIs |
| catalogue | Node.js 24 | Deploys the service and loads MongoDB master data if empty |
| user | Node.js 24 | Deploys the service (uses MongoDB and Redis) |
| cart | Node.js 24 | Deploys the service (uses Redis and catalogue) |
| shipping | Java 25, Maven 3.9 | Builds the JAR, loads MySQL data, creates the app DB user |
| payment | Python 3.14, Gunicorn | Deploys into a virtualenv (uses cart, user and RabbitMQ) |
| mongodb | MongoDB 7.0 | Installs and allows remote connections |
| redis | Redis 7 | Installs, allows remote connections, disables protected mode |
| mysql | MySQL 8.4 | Installs and sets the root password |
| rabbitmq | RabbitMQ | Installs and creates the application user |

## Repository layout

```
.
├── ansible.cfg          # Default inventory and YAML output
├── inventory.ini        # One host group per component
├── main.yaml            # Configures one component
├── roboshop.yaml        # Creates or deletes EC2 instances and Route 53 records
├── group_vars/all/      # Shared hostnames and secret lookups
└── roles/               # Component roles, plus common and example
```

## Ansible concepts used

- **Inventory and group_vars:** host groups per component and shared variables in `group_vars/all`.
- **Dynamic playbook:** `main.yaml` uses `{{ component }}` for both the hosts and the role.
- **Roles:** `tasks`, `templates`, `files`, `handlers`, `vars`, `defaults` and `meta`.
- **Role reuse:** `include_role` with `tasks_from` for the shared steps in `roles/common` (app, Node.js, Java, Python, systemd setup and restart).
- **Role dependencies:** `catalogue` depends on `example` (a learning demo).
- **Variable precedence:** `catalogue` defines `trainer` in both `defaults` and `vars`; `vars` wins.
- **Jinja2 templates:** systemd unit files and the Nginx configuration.
- **Handlers:** Nginx restarts when its configuration changes.
- **Loops, conditionals and register:** used for EC2, Route 53, file cleanup and data loading.
- **Error handling and tags:** `ignore_errors` and the `mysql` tag in `shipping`.
- **Secrets:** AWS Secrets Manager through the `amazon.aws.aws_secret` lookup. Earlier Ansible Vault variables remain commented out.

### Modules

`ec2_instance`, `route53`, `user`, `file`, `find`, `get_url`, `unarchive`, `copy`, `template`, `replace`, `dnf`, `package`, `pip`, `npm`, `service`, `systemd_service`, `rabbitmq_user`, `command`, `shell`, `debug`, `include_role`

## Prerequisites

- RHEL 9 compatible target servers
- AWS credentials on the control node with EC2, Route 53 and Secrets Manager access
- A security group named `roboshop-common` and a Route 53 hosted zone
- Secrets in `us-east-1`: `roboshop/prod/ansible`, `mysql`, `rabbitmq` and `shipping` (all under `roboshop/prod/`)

```bash
ansible-galaxy collection install amazon.aws community.general community.rabbitmq
pip install boto3 botocore jmespath
```

Update the domain, AMI ID and hostnames to match your AWS account.

## Usage

Create instances and DNS records:

```bash
ansible-playbook roboshop.yaml -e '{"instances":["mongodb","redis","mysql","rabbitmq","catalogue","user","cart","shipping","payment","frontend"]}'
```

Configure the components, databases first:

```bash
for c in mongodb redis mysql rabbitmq catalogue user cart shipping payment frontend; do
  ansible-playbook main.yaml -e component=$c || break
done
```

Delete instances and DNS records:

```bash
ansible-playbook roboshop.yaml -e action=delete -e '{"instances":["mongodb","redis"]}'
```

## Known limitations

- The default `instances` list in `roboshop.yaml` contains a typo (`mongodbbbb`), so pass the list explicitly.
- `shipping` logs in to MySQL as `root` with `shipping_db_password`, so it must match the root password.
- Several `command` and `shell` tasks are not idempotent.
