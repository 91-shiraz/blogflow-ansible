# BlogFlow Ansible

This repository configures the DevOps EC2 and application EC2 node exporters.

## Roles

- `common`: base packages, Java, Git, AWS CLI and Terraform
- `jenkins`: Jenkins service and required plugins
- `prometheus`: Prometheus service and scrape configuration
- `grafana`: Grafana service and Prometheus datasource provisioning
- `node_exporter`: node_exporter service

## Prerequisites

- Ansible installed locally
- SSH access to the DevOps and application EC2s
- Inventory hosts replaced in `inventory/dev`
- Grafana password supplied securely

## Configure secrets

Create an encrypted Vault file:

```bash
cp group_vars/vault.yml.example group_vars/vault.yml
ansible-vault encrypt group_vars/vault.yml
```

Or pass `-e grafana_admin_password=<generated-password>` from an out-of-repository secure source.
Do not commit the real password.

## Run

Replace `CHANGE_ME` inventory targets and private IP targets before running.

```bash
ansible-playbook -i inventory/dev site.yml --ask-vault-pass
ansible-playbook -i inventory/dev app.yml --ask-vault-pass
```

## Idempotency

Run the DevOps playbook twice and review `changed=`:

```bash
ansible-playbook -i inventory/dev site.yml --ask-vault-pass
```

Package-manager and service tasks should be converged after the first run. Configuration-specific differences should be explained in the submission if a rerun reports changes.

## Monitoring

- Prometheus is configured with Prometheus itself and static node_exporter targets.
- `roles/prometheus/files/blogflow-alerts.yml` contains the `InstanceDown` alert.
- Grafana provisions the Prometheus datasource and `BlogFlow Node Monitoring` dashboard automatically.
- Dashboard JSON is stored in `roles/grafana/files/blogflow-node-dashboard.json`.

Set `node_exporter_targets` in `group_vars/devops.yml` to the DevOps, frontend and backend private IP addresses plus port `9100`.
