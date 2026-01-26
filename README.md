# Ansible Server Setup & Hardening

This project provides a complete infrastructure-as-code (IaC) solution to provision, configure, and secure Ubuntu Linux servers using **Ansible**.

## Features
- **OS Management:** Full system update and package cleanup.
- **Docker Ready:** Automated installation of Docker CE and Docker Compose.
- **Security Hardening:** UFW Firewall configuration (allowing only 22, 80, 443).
- **SSH Hardening:** Disabling Root login and password authentication.

## Project Structure
- `site.yml` - The master playbook that orchestrates the entire setup.
- `inventory.ini` - Target server definitions.
- `playbooks/` - Individual playbooks for modularity.

## How to Use

1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/ansible-server-setup.git](https://github.com/YOUR_USERNAME/ansible-server-setup.git)
