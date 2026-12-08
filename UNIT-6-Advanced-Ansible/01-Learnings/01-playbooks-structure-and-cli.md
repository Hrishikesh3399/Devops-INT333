# Ansible Playbooks, Structure, and Command-Line Usage

## 1. Playbooks and Their Structure

An **Ansible Playbook** is a YAML file containing an ordered list of **plays** that map target host groups to **tasks**.

### Anatomy of a Playbook
```yaml
---
- name: Configure Web Servers          # Play 1 name
  hosts: webservers                    # Target inventory group
  become: true                         # Privilege escalation (sudo)
  vars:
    http_port: 80

  tasks:
    - name: Install nginx              # Task 1
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Ensure nginx is running    # Task 2
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

Key structural elements:
- `---` starts a YAML document; indentation uses **2 spaces** (never tabs).
- **Play:** Top-level list item (`- name: ...`, `hosts: ...`). A playbook can contain multiple plays (e.g., Play 1 configures `webservers`, Play 2 configures `databases`).
- **Tasks:** Executed sequentially from top to bottom across all hosts in the play.
- **FQCN (Fully Qualified Collection Name):** Modern Ansible prefers `ansible.builtin.apt` instead of short `apt` to avoid module name collisions.

---

## 2. Running Playbooks and CLI Usage (`ansible-playbook`)

- **Syntax check:** `ansible-playbook site.yml --syntax-check`
- **Dry-run (Check mode) + Diff:** `ansible-playbook site.yml --check --diff`
- **Run against specific host/group:** `ansible-playbook site.yml --limit web01`
- **Pass extra runtime variables:** `ansible-playbook site.yml -e "http_port=8080"`
- **Verbose debugging:** `-v`, `-vv`, `-vvv` (SSH connection debugging)
- **Step-by-step confirmation:** `--step`

---

## 3. Real-World Playbook Example (Cross-OS Web Server + Firewall)

```yaml
---
- name: Real-world Cross-OS Apache Web Server Setup
  hosts: webservers
  become: true

  tasks:
    - name: Install Apache on Ubuntu/Debian
      ansible.builtin.apt:
        name: apache2
        state: present
        update_cache: true
      when: ansible_os_family == "Debian"

    - name: Install Apache on CentOS/RHEL
      ansible.builtin.dnf:
        name: httpd
        state: present
      when: ansible_os_family == "RedHat"

    - name: Allow HTTP traffic on Ubuntu UFW
      community.general.ufw:
        rule: allow
        port: "80"
        proto: tcp
      when: ansible_os_family == "Debian"
```

---

## Important Exam Points

1. YAML uses **spaces, never tabs**; lists start with `- ` and key-value pairs use `key: value`.
2. `--syntax-check` validates YAML/Ansible syntax; `--check` simulates changes (dry-run); `--diff` prints line-by-line file differences.
3. Prefer **FQCN** (`ansible.builtin.copy`, `ansible.builtin.service`) in modern Ansible playbooks.
