# Linux Server Baseline & Nginx Deployment

A practical Ansible project that configures a Linux web server using an inventory, playbook, reusable role, variables, Jinja2 template, and handler.

## What it demonstrates

- Inventory-driven host targeting
- Playbooks and reusable roles
- Privilege escalation with `become`
- Idempotent package and service configuration
- Variables and Jinja2 templates
- Handlers that restart a service only when its configuration/content changes
- Automated syntax validation and Ansible linting in GitHub Actions

## Project structure

```text
.
├── ansible.cfg
├── inventory.ini
├── site.yml
└── roles/
    └── nginx/
        ├── defaults/main.yml
        ├── handlers/main.yml
        ├── tasks/main.yml
        └── templates/index.html.j2
```

## Requirements

- Linux control node with Python 3
- Ansible Core
- A managed Linux host with SSH access and privilege-escalation permissions
- A supported package manager and an nginx package in the host's configured repositories

The included inventory targets localhost for a simple lab. For a remote host, replace the sample inventory entry with your server address and configure SSH access securely.

## Run the playbook

From this directory:

```bash
ansible --version
ansible-inventory --list
ansible-playbook --syntax-check site.yml
ansible-playbook site.yml --ask-become-pass
```

On a remote host, add an inventory entry similar to:

```ini
[webservers]
web-01 ansible_host=192.0.2.10 ansible_user=ec2-user
```

Use your actual private IP/DNS name and SSH user. Do not commit private keys, passwords, or production inventory details.

After a successful run, verify nginx on the managed host:

```bash
systemctl status nginx
curl http://localhost/
```

## Idempotency

Run the playbook a second time without changing variables or templates. Ansible should report no changes for tasks whose desired state is already present. A template change triggers the handler to restart nginx.

## Safety notes

- The playbook uses privilege escalation to install packages and manage a system service.
- Review the inventory before running against remote hosts.
- Test in a disposable VM before using a production server.
- This is a learning project, not a production hardening baseline. TLS, firewall policy, patch strategy, monitoring, and OS-specific controls must be designed for the target environment.

## CI checks

GitHub Actions runs Ansible syntax validation and `ansible-lint` against this project. CI does not connect to or modify a real server.
