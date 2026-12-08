# Practical 1: Write and Execute Ansible Playbooks for Packages and Services

## Aim

To write and execute an Ansible playbook using variables, facts, Jinja2 templates, and handlers to automate package installation and web server service configuration on Linux nodes.

---

## Requirements

- Control Node with Ansible installed
- 1 or more Managed Nodes (Ubuntu 22.04 or CentOS/RHEL 8/9) reachable via SSH key
- `sudo` privileges on Managed Nodes

---

## Theory

Playbooks replace multi-step manual configuration with repeatable YAML automation. By combining:
- **Variables (`vars:`)** for configurable values (`http_port`, `app_title`),
- **Facts (`ansible_facts`)** for OS-aware package/service selection,
- **Jinja2 Templates (`.j2`)** for dynamic HTML/config files, and
- **Handlers (`notify`)** so Nginx/Apache restarts **only** when its config changes,

the playbook stays clean, fast, and idempotent.

---

## Procedure

### Step 1: Create Project Structure (`~/ansible-playbook-lab/`)
Set up `inventory.ini`, `templates/index.html.j2`, and `web_setup.yml`.

### Step 2: Run Syntax Check and Dry-Run
Use `--syntax-check` and `--check --diff` before applying changes.

### Step 3: Execute the Playbook (`ansible-playbook`)
Apply the configuration and verify the handler fires on the first run.

### Step 4: Verify Web Response and Idempotency
Check `curl http://<MANAGED_NODE_IP>` and run the playbook a second time to confirm `changed=0`.

---

## Commands and Configuration

Create project directories:

```bash
mkdir -p ~/ansible-playbook-lab/templates && cd ~/ansible-playbook-lab
```

Create `inventory.ini`:

```ini
[webservers]
web01 ansible_host=<MANAGED_NODE_IP> ansible_user=<REMOTE_USER> ansible_ssh_private_key_file=/path/to/<YOUR_KEY>.pem
```

Create Jinja2 template `templates/index.html.j2`:

```html
<!DOCTYPE html>
<html>
<head><title>{{ app_title }}</title></head>
<body>
  <h1>{{ app_title }}</h1>
  <p>Server Hostname: {{ ansible_facts['hostname'] }}</p>
  <p>OS: {{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}</p>
  <p>IP Address: {{ ansible_facts['default_ipv4']['address'] }}</p>
</body>
</html>
```

Create playbook `web_setup.yml`:

```yaml
---
- name: Automate Package Installation and Web Service Configuration
  hosts: webservers
  become: true

  vars:
    app_title: "INT333 Ansible Playbook Lab"
    web_pkg: "{{ 'apache2' if ansible_facts['os_family'] == 'Debian' else 'httpd' }}"
    doc_root: "/var/www/html"

  tasks:
    - name: Update apt cache (Ubuntu/Debian only)
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600
      when: ansible_facts['os_family'] == 'Debian'

    - name: Install Apache web server package
      ansible.builtin.package:
        name: "{{ web_pkg }}"
        state: present

    - name: Deploy dynamic index.html from Jinja2 template
      ansible.builtin.template:
        src: templates/index.html.j2
        dest: "{{ doc_root }}/index.html"
        mode: "0644"
      notify: Restart web service

    - name: Ensure web service is running and enabled at boot
      ansible.builtin.service:
        name: "{{ web_pkg }}"
        state: started
        enabled: true

  handlers:
    - name: Restart web service
      ansible.builtin.service:
        name: "{{ web_pkg }}"
        state: restarted
```

Validate, dry-run, execute, and verify:

```bash
ansible-playbook -i inventory.ini web_setup.yml --syntax-check
ansible-playbook -i inventory.ini web_setup.yml --check --diff
ansible-playbook -i inventory.ini web_setup.yml

# Verify web output
curl -s http://<MANAGED_NODE_IP>

# Idempotency check (should show changed=0)
ansible-playbook -i inventory.ini web_setup.yml
```

---

## Expected Output

*(Illustrative output)*

```text
PLAY [Automate Package Installation and Web Service Configuration] *************

TASK [Gathering Facts] *********************************************************
ok: [web01]

TASK [Install Apache web server package] ***************************************
changed: [web01]

TASK [Deploy dynamic index.html from Jinja2 template] **************************
changed: [web01]

TASK [Ensure web service is running and enabled at boot] ***********************
ok: [web01]

RUNNING HANDLER [Restart web service] ******************************************
changed: [web01]

PLAY RECAP *********************************************************************
web01                      : ok=5    changed=3    unreachable=0    failed=0
```

---

## Result

An Ansible playbook using variables, OS facts, Jinja2 templates, and handlers was written, validated, executed, and verified to configure Apache idempotently across runs.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `ERROR! We were unable to read either as JSON nor YAML` | Invalid YAML indentation or missing space after `:` | Check 2-space indentation and run `--syntax-check`. |
| `AnsibleUndefinedVariable: 'dict object' has no attribute 'default_ipv4'` | `gather_facts: false` set or network interface down | Ensure `gather_facts: true` (default). |
| Handler did not run | Template file was already identical on target (`ok` instead of `changed`) | Handlers only run when the notifying task changes state. |
