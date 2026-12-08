# Ansible Installation and Setup Guide

This guide covers installing Ansible on **Ubuntu Linux** and **CentOS / RHEL**, plus configuring `ansible.cfg` and SSH keys.

> **Important:** Ansible Control Node requires **Linux, macOS, or WSL2** (Windows natively cannot act as a Control Node). Managed Nodes only need **SSH** and **Python 3**.

---

## 1. Prerequisites

- **Control Node:** Ubuntu 20.04/22.04/24.04 LTS or CentOS/RHEL/Rocky 8/9 with Python 3.10+
- **Managed Nodes:** SSH daemon (`sshd`) running on port 22 and Python 3 installed
- **Network:** Control Node can reach Managed Nodes over TCP port 22

---

## 2. Installation Steps

### Method A: Ubuntu (`apt` via Official PPA — Recommended)
```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
```

### Method B: CentOS / RHEL / Rocky Linux (`dnf` / `yum`)
```bash
# Enable EPEL repository first
sudo dnf install -y epel-release
sudo dnf install -y ansible
```
*(On older CentOS 7, use `sudo yum install -y epel-release && sudo yum install -y ansible`.)*

### Method C: Python `pipx` / `pip` (Cross-Distro Latest Version)
- `ansible-core`: Minimal engine only (`pipx install ansible-core`).
- `ansible`: Full community bundle with AWS/Azure/Docker collections (`pipx install --include-deps ansible`).

```bash
sudo apt install -y pipx python3-pip
pipx install --include-deps ansible
pipx ensurepath
```

---

## 3. Configuration (`ansible.cfg`)

Ansible searches for `ansible.cfg` in this priority order:
1. `ANSIBLE_CONFIG` environment variable
2. `./ansible.cfg` (in current project directory — **recommended**)
3. `~/.ansible.cfg`
4. `/etc/ansible/ansible.cfg`

Minimal project `ansible.cfg`:
```ini
[defaults]
inventory = ./inventory.ini
remote_user = ubuntu
retry_files_enabled = False
```

---

## 4. Verification

```bash
ansible --version
ansible localhost -c local -m ping
```
Expected: `ansible [core 2.x.x]` and `localhost | SUCCESS => {"changed": false, "ping": "pong"}`.

---

## 5. Troubleshooting

- **`add-apt-repository: command not found`:** Install `software-properties-common`.
- **Locale UTF-8 error (`Ansible requires a UTF-8 locale`):** Run `export LC_ALL=C.UTF-8`.
- **Managed node missing Python:** Bootstrap it from Ansible using `raw`:
  `ansible all -i inventory.ini -b -m raw -a "apt-get update && apt-get install -y python3"`
