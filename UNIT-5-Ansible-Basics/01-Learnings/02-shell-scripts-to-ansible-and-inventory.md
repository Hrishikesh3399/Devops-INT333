# From Shell Scripts to Ansible & Basic Inventory Files

## 1. From Shell Scripts to Ansible

Every DevOps student starts by writing bash scripts (`setup.sh`) to automate server setup. However, shell scripts break quickly at scale:

| Aspect | Shell Script (`setup.sh`) | Ansible |
| :--- | :--- | :--- |
| **Idempotency** | Must write `if ! dpkg -l ...` checks manually | Built-in (`state: present` is safe to re-run) |
| **Multi-server execution** | Requires `for host in ...; do ssh ...` loops | Native parallel SSH execution across groups |
| **OS Portability** | `apt` script fails on CentOS `dnf` | `ansible.builtin.package` or facts handle both |
| **Error Handling** | Continues blindly unless `set -e` / traps added | Stops per-host on module failure automatically |
| **Reporting** | Raw terminal text | Clear `ok`, `changed`, `failed` summary recap |

---

## 2. Basic Inventory Files

An **inventory file** tells Ansible which servers exist, how to group them, and how to connect to them. The default system inventory is `/etc/ansible/hosts`, though in projects you keep a local `inventory.ini` or `inventory.yml` inside your repo.

### INI Format (`inventory.ini`)
```ini
# Ungrouped host
bastion.lab.local

[webservers]
web01 ansible_host=<WEB1_IP>
web02 ansible_host=<WEB2_IP>

[databases]
db01 ansible_host=<DB1_IP>

# Group of groups
[prod:children]
webservers
databases

# Variables applied to all webservers
[webservers:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=/path/to/<YOUR_KEY>.pem
```

### YAML Format (`inventory.yml`)
```yaml
all:
  children:
    webservers:
      hosts:
        web01:
          ansible_host: <WEB1_IP>
        web02:
          ansible_host: <WEB2_IP>
      vars:
        ansible_user: ubuntu
        ansible_ssh_private_key_file: /path/to/<YOUR_KEY>.pem
```

### Common Behavioral Inventory Variables
- `ansible_host`: Actual IP or DNS name if different from alias (`web01`).
- `ansible_user`: SSH username (e.g., `ubuntu`, `ec2-user`, `devops`).
- `ansible_port`: Custom SSH port (if not `22`).
- `ansible_ssh_private_key_file`: Path to SSH private key.
- `ansible_connection`: Connection type (`ssh` default, `local` for localhost).

---

## 3. Ansible Inventory Security (Important!)

- **NEVER store plaintext `ansible_password` or `ansible_become_password` in inventory files.** If pushed to Git, anyone can log into your servers.
- **Use SSH Key-Based Authentication:** Pair `ansible_user` with SSH keys (via `ssh-agent` or `ansible_ssh_private_key_file` pointing outside the repo).
- **Use Ansible Vault for Secrets:** If passwords or API tokens are required in `group_vars/` or `host_vars/`, encrypt them with `ansible-vault encrypt`.
- **Restrict File Permissions:** Keep private keys `chmod 600` or `400` and avoid committing local lab `inventory.ini` files containing internal prod IPs unless sanitized.
- **Avoid `StrictHostKeyChecking=no` in production:** Only disable host key checking in disposable local labs; in production, manage `known_hosts` properly to prevent MITM attacks.

---

## Important Exam Points

1. Know how to convert a manual SSH loop bash script problem into why Ansible is better (**idempotency, parallelism, structured JSON output, OS abstraction**).
2. Understand INI `[group]` and `[parent:children]` syntax vs YAML `children:` / `hosts:` / `vars:` syntax.
3. Explain **inventory security**: no plaintext passwords, SSH key auth, and **Ansible Vault** for sensitive variables.
