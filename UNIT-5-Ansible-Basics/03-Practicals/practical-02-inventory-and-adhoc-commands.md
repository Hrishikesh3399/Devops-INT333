# Practical 2: Create Inventory Files and Run Ad-Hoc Commands

## Aim

To create structured INI and YAML Ansible inventory files with host groups and group variables, inspect them using `ansible-inventory`, and execute ad-hoc commands for system inspection, package management, file operations, and service control.

---

## Requirements

- Control Node with Ansible installed and SSH key access to 1 or more Linux Managed Nodes
- `sudo` privileges on Managed Nodes

---

## Theory

**Ad-hoc commands** are one-line Ansible commands used for quick operational tasks (like checking disk space across 20 servers, restarting a service, or installing a security patch) without writing a full YAML playbook.

Ad-hoc syntax: `ansible <host_pattern> -i <inventory> -m <module> -a "<module_args>" [-b]`

---

## Procedure

### Step 1: Create INI and YAML Inventory Files
Define `[webservers]`, `[databases]`, and a parent group `[production:children]`.

### Step 2: Verify Inventory Structure
Use `ansible-inventory --graph` and `--list`.

### Step 3: Run Read-Only Ad-Hoc Commands (`ping`, `setup`, `command`)
Check host reachability, OS facts, and uptime.

### Step 4: Run State-Changing Ad-Hoc Commands (`apt`/`dnf`, `copy`, `user`, `service`)
Install `tree` or `nginx`, copy a file, create a user, and verify idempotency by running the same ad-hoc command twice.

---

## Commands and Configuration

### 1. Create INI Inventory (`~/ansible-lab/inventory.ini`)

```ini
[webservers]
web01 ansible_host=<WEB1_IP>

[databases]
db01 ansible_host=<DB1_IP>

[production:children]
webservers
databases

[production:vars]
ansible_user=<REMOTE_USER>
ansible_ssh_private_key_file=/path/to/<YOUR_KEY>.pem
```

### 2. Equivalent YAML Inventory (`~/ansible-lab/inventory.yml`)

```yaml
all:
  children:
    production:
      children:
        webservers:
          hosts:
            web01:
              ansible_host: <WEB1_IP>
        databases:
          hosts:
            db01:
              ansible_host: <DB1_IP>
      vars:
        ansible_user: <REMOTE_USER>
        ansible_ssh_private_key_file: /path/to/<YOUR_KEY>.pem
```

### 3. Inspect Inventory

```bash
ansible-inventory -i inventory.ini --graph
ansible-inventory -i inventory.yml --list
```

### 4. Execute Ad-Hoc Commands

```bash
# 1. Ping all hosts
ansible all -i inventory.ini -m ping

# 2. Gather OS & IP facts from webservers
ansible webservers -i inventory.ini -m setup -a "filter=ansible_distribution*"

# 3. Check disk usage and uptime
ansible production -i inventory.ini -m command -a "uptime"
ansible production -i inventory.ini -m shell -a "df -h /"

# 4. Install a package (Ubuntu: apt; CentOS/RHEL: dnf; Cross-OS: package)
ansible webservers -i inventory.ini -b -m package -a "name=tree state=present"

# 5. Install and start nginx on webservers (Ubuntu example)
ansible webservers -i inventory.ini -b -m apt -a "name=nginx state=present update_cache=yes"
ansible webservers -i inventory.ini -b -m service -a "name=nginx state=started enabled=yes"

# 6. Copy a file and create a user
ansible webservers -i inventory.ini -b -m copy -a "content='INT333 Ad-Hoc Lab\n' dest=/tmp/adhoc.txt mode=0644"
ansible webservers -i inventory.ini -b -m user -a "name=devops_student state=present shell=/bin/bash"

# 7. Re-run package install to verify idempotency (changed: false)
ansible webservers -i inventory.ini -b -m package -a "name=tree state=present"
```

---

## Expected Output

*(Illustrative output)*

```text
$ ansible-inventory -i inventory.ini --graph
@all:
  |--@ungrouped:
  |--@production:
     |--@webservers:
     |  |--web01
     |--@databases:
        |--db01

$ ansible webservers -i inventory.ini -b -m package -a "name=tree state=present"
web01 | CHANGED => {
    "changed": true
}

# Re-running the same command (idempotent):
$ ansible webservers -i inventory.ini -b -m package -a "name=tree state=present"
web01 | SUCCESS => {
    "changed": false
}
```

---

## Result

Structured INI and YAML inventories were created and validated, and Ansible ad-hoc commands were executed across host groups to gather facts, install packages, copy files, create users, and manage services idempotently.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `[WARNING]: Could not match supplied host pattern` | Typo in group name or wrong `-i` file | Verify group names with `ansible-inventory -i <file> --graph`. |
| `MODULE FAILURE: /bin/sh: 1: /usr/bin/python: not found` | Managed node lacks Python 3 | Install `python3` on managed node (or set `ansible_python_interpreter=/usr/bin/python3`). |
| `Failed to lock apt for exclusive operation` | Unattended upgrades running on Ubuntu | Wait a few seconds and retry the ad-hoc command. |
