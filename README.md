# BlogFlow Ansible

Ansible playbooks for provisioning the BlogFlow DevOps host and application monitoring agents.

## Overview

This repository automates configuration of:

- **DevOps host**: common packages, Jenkins, Prometheus, Grafana
- **Application hosts**: Node Exporter

## Repository Structure

- `inventory/` - environment inventories
- `group_vars/` - group variables and vault example
- `roles/` - Ansible roles (`common`, `jenkins`, `prometheus`, `grafana`, `node_exporter`)
- `site.yml` - DevOps host playbook
- `app.yml` - application host playbook

## Prerequisites

- Ansible installed on the control machine
- SSH access to managed hosts
- Inventory values updated for your environment
- Required secrets provided securely (Ansible Vault or CI secret injection)

## Secrets

Do not commit real credentials. Use the provided example as a template:

```bash
cp group_vars/vault.yml.example group_vars/vault.yml
ansible-vault encrypt group_vars/vault.yml
```

Alternatively, pass sensitive values at runtime from a secure secret store.

## Usage

Update inventory and target values, then run:

```bash
ansible-playbook -i inventory/dev site.yml --ask-vault-pass
ansible-playbook -i inventory/dev app.yml --ask-vault-pass
```

## Notes

- Prometheus is configured with static scrape targets defined in `group_vars/devops.yml`.
- Grafana datasource and dashboard provisioning are managed by the Grafana role.
- Review changes with `--check --diff` before applying to shared environments.
