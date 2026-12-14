# Ansible Configuration Management Portfolio

[![Ansible CI](https://github.com/RepoforKumar/ansible-examples/actions/workflows/main.yml/badge.svg?branch=master)](https://github.com/RepoforKumar/ansible-examples/actions/workflows/main.yml)

This repository contains a practical Ansible project and a collection of historical Ansible examples.

## Recommended starting point

### [Linux Server Baseline & Nginx Deployment](projects/01-linux-server-baseline/)

A focused configuration-management project that uses an inventory, playbook, reusable role, variables, Jinja2 template, handler, and idempotent package/service tasks to configure an nginx web server.

**Skills demonstrated:** Ansible inventory, YAML playbooks, roles, privilege escalation, variables, templates, handlers, idempotency, syntax validation, and ansible-lint.

The project includes a localhost lab inventory and instructions for adapting it to a remote Linux host. GitHub Actions validates playbook syntax and runs Ansible linting; it does not connect to or change a real server.

## Repository structure

```text
projects/
  01-linux-server-baseline/
    ansible.cfg
    inventory.ini
    site.yml
    roles/nginx/
      defaults/
      handlers/
      tasks/
      templates/
.github/
  workflows/
    main.yml

# Historical upstream examples are retained in their original folders:
jboss-standalone/
lamp_haproxy/
lamp_simple/
lamp_simple_rhel7/
...
```

## Historical examples and attribution

This repository is a fork of [ansible/ansible-examples](https://github.com/ansible/ansible-examples), the official Ansible examples repository. The original repository is archived. Its historical examples are retained as reference material and remain attributable to their upstream authors and contributors.

The Linux Server Baseline & Nginx Deployment project under `projects/` is a separate portfolio exercise. It is not a claim of authorship over the upstream examples.

## Requirements

- Python 3
- Ansible Core
- Linux managed host(s) with SSH access and appropriate privilege-escalation permissions

See the project README for setup, execution, and safety instructions.

## Scope and safety

The examples are intended for learning and demonstration. Review playbooks and inventory before execution, test on disposable systems first, and never commit passwords, private keys, or production host details. A successful CI run checks syntax and lint rules; it does not prove deployment against a live server.
