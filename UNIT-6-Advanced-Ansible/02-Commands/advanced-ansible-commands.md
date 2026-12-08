# Advanced Ansible – Command Reference

> **Note:** All sample outputs shown below are **illustrative**.

---

## 1. Check Playbook Syntax

- **Syntax:** `ansible-playbook <playbook.yml> --syntax-check`
- **What it does:** Parses YAML and Ansible keywords without connecting to any hosts.
- **Example:**
```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
```
- **Expected Output (Illustrative):**
```text
playbook: site.yml
```

---

## 2. Dry-Run Playbook with File Diffs (`--check --diff`)

- **Syntax:** `ansible-playbook -i <inventory> <playbook.yml> --check --diff`
- **What it does:** Simulates execution without making real changes on remote servers and displays before/after file diffs.
- **Example:**
```bash
ansible-playbook -i inventory.ini site.yml --check --diff
```
- **Expected Output (Illustrative):**
```text
TASK [Deploy index.html] *******************************************************
--- before: /var/www/html/index.html
+++ after: /home/ubuntu/.ansible/tmp/index.html
@@ -1 +1 @@
-Old Title
+INT333 Automated Deployment
changed: [web01]
```

---

## 3. Execute Playbook with Extra Variables, Limits, and Tags

- **Syntax:** `ansible-playbook -i <inventory> <playbook.yml> [--limit <host>] [--tags <tag>] [--skip-tags <tag>] [-e "<var>=<val>"]`
- **What it does:** Targets a subset of hosts, filters tasks by tag, or overrides variables at runtime.
- **Example:**
```bash
ansible-playbook -i inventory.ini site.yml --limit web01 --tags deploy -e "http_port=8080"
```
- **Expected Output (Illustrative):**
```text
PLAY [Configure Web Servers] ***************************************************
TASK [Deploy web application] **************************************************
changed: [web01]
PLAY RECAP *********************************************************************
web01                      : ok=2    changed=1    unreachable=0    failed=0
```

---

## 4. Create a Role Skeleton (`ansible-galaxy init`)

- **Syntax:** `ansible-galaxy init <role_name>`
- **What it does:** Generates the standard role directory tree (`tasks/`, `handlers/`, `templates/`, `files/`, `vars/`, `defaults/`, `meta/`).
- **Example:**
```bash
mkdir -p roles && cd roles
ansible-galaxy init webserver
```
- **Expected Output (Illustrative):**
```text
- Role webserver was created successfully
```

---

## 5. Install AWS Collection from Ansible Galaxy

- **Syntax:** `ansible-galaxy collection install <namespace.collection>`
- **What it does:** Downloads Ansible collections (e.g., `amazon.aws`) from Ansible Galaxy.
- **Example:**
```bash
ansible-galaxy collection install amazon.aws
```
- **Expected Output (Illustrative):**
```text
Starting galaxy collection install process
Process install dependency map
Starting collection install process
Installing 'amazon.aws:8.2.0' to '/home/ubuntu/.ansible/collections/ansible_collections/amazon/aws'
```

---

## 6. Encrypt and Run Secrets with Ansible Vault (`ansible-vault`)

- **Syntax:**
  - `ansible-vault create <secrets.yml>`
  - `ansible-vault encrypt <file.yml>`
  - `ansible-vault view <secrets.yml>`
  - `ansible-playbook site.yml --ask-vault-pass`
- **What it does:** Encrypts YAML variable files (AES-256) so sensitive variables can be stored safely.
- **Example:**
```bash
ansible-vault encrypt group_vars/prod_secrets.yml
ansible-playbook -i inventory.ini site.yml --ask-vault-pass
```
- **Expected Output (Illustrative):**
```text
New Vault password:
Confirm New Vault password:
Encryption successful
```

---

## 7. Query AWS Dynamic Inventory (`ansible-inventory`)

- **Syntax:** `ansible-inventory -i aws_ec2.yml --graph`
- **What it does:** Queries AWS EC2 API and prints grouped running instances matching the plugin filter.
- **Example:**
```bash
ansible-inventory -i aws_ec2.yml --graph
```
- **Expected Output (Illustrative):**
```text
@all:
  |--@ungrouped:
  |--@aws_ec2:
  |  |--ec2-<EC2_IP_DASHED>.ap-south-1.compute.amazonaws.com
  |--@role_web:
     |--ec2-<EC2_IP_DASHED>.ap-south-1.compute.amazonaws.com
```
