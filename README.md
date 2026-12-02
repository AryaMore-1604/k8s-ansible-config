# Kubernetes Infrastructure Ansible Configuration

An Ansible automation repository for preparing Kubernetes nodes and
configuring Prometheus monitoring and Alertmanager notifications.

## Project Objectives

- Prepare Linux nodes with Kubernetes networking prerequisites.
- Install and configure Prometheus Node Exporter.
- Deploy and validate Prometheus configuration.
- Deploy and validate Alertmanager configuration.
- Manage infrastructure through reusable Ansible roles.

## Ansible Roles

| Role | Purpose |
|---|---|
| node-setup | Installs prerequisites, loads kernel modules and configures sysctl |
| node-exporter | Installs and configures Prometheus Node Exporter |
| prometheus-config | Deploys and validates Prometheus configuration |
| alertmanager-config | Deploys and validates Alertmanager configuration |

## Repository Structure

    k8s-ansible-config/
    ├── ansible.cfg
    ├── inventories/
    │   └── hosts.ini
    ├── playbooks/
    │   └── site.yml
    ├── requirements.yml
    └── roles/
        ├── node-setup/
        ├── node-exporter/
        ├── prometheus-config/
        └── alertmanager-config/

## Prerequisites

- Ansible Core 2.20 or compatible version.
- Ubuntu/Debian-based managed Linux servers.
- SSH access and sudo privileges on managed servers.
- Python 3 on managed servers.
- Prometheus and Alertmanager installed on their respective servers.
- promtool and amtool available for configuration validation.
- Appropriate service accounts and systemd services.

Install the required Ansible collections:

    ansible-galaxy collection install -r requirements.yml

## Inventory Configuration

Edit inventories/hosts.ini and add the IP addresses of your managed servers.

The inventory contains three groups:

- kubernetes_nodes
- prometheus_servers
- alertmanager_servers

Configure SSH access securely. Do not store private keys or passwords
inside this repository.

## Monitoring Target Configuration

Prometheus Node Exporter targets are configured through
`prometheus_node_exporter_targets`.

Example:

    prometheus_node_exporter_targets:
      - "10.0.1.11:9100"
      - "10.0.1.12:9100"

Replace these example addresses with the private IP addresses of your
managed Linux nodes when you deploy the project.

Node Exporter listens on `127.0.0.1` by default. For scraping from a
separate Prometheus server, configure `node_exporter_listen_address`
to use the node's reachable private interface. Restrict TCP port 9100
through your firewall to trusted monitoring servers.

## Validation

Check the inventory:

    ansible-inventory --graph

Check playbook syntax:

    ansible-playbook playbooks/site.yml --syntax-check

## Execution

After configuring and verifying the inventory, test connectivity:

    ansible all -m ping

Preview changes:

    ansible-playbook playbooks/site.yml --check --diff

Apply configuration only after reviewing the inventory and proposed changes:

    ansible-playbook playbooks/site.yml

## Security Notes

- Keep SSH private keys outside the repository.
- Use Ansible Vault for sensitive variables.
- Restrict Node Exporter port 9100 to trusted monitoring hosts.
- Never commit passwords, tokens, private keys, or cloud credentials.
- Review configuration changes before applying them to production.

## Important Scope

The Prometheus and Alertmanager roles manage standalone Linux monitoring
servers. They do not directly modify Prometheus Operator resources or
Kubernetes GitOps manifests.

## Project Status

- Four Ansible roles implemented.
- Main site playbook created.
- Ansible inventory structure configured.
- Ansible collection dependencies declared.
- Playbook syntax validation completed.
- Managed-server deployment pending inventory and prerequisite verification.
