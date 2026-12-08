# Ansible Basics – Command Reference

> **Note:** All sample outputs shown below are **illustrative**. Replace `<INVENTORY>` with `-i inventory.ini` when not using `/etc/ansible/hosts`.

---

## 1. Check Ansible Version and Paths

- **Syntax:** `ansible --version`
- **What it does:** Shows installed Ansible Core version, active `ansible.cfg` path, Python version, and module search path.
- **Example:**
```bash
ansible --version
```
- **Expected Output (Illustrative):**
```text
ansible [core 2.16.6]
  config file = /home/ubuntu/ansible-lab/ansible.cfg
  configured module search path = ['/home/ubuntu/.ansible/plugins/modules']
  python version = 3.10.12
```

---

## 2. Inspect Inventory Graph and Variables (`ansible-inventory`)

- **Syntax:** `ansible-inventory -i <inventory_file> --graph [--vars]`
- **What it does:** Visualizes host groups and variables parsed from an INI or YAML inventory.
- **Example:**
```bash
ansible-inventory -i inventory.ini --graph
```
- **Expected Output (Illustrative):**
```text
@all:
  |--@ungrouped:
  |--@webservers:
  |  |--web01
  |  |--web02
  |--@databases:
     |--db01
```

---

## 3. Test Connectivity (`ping` Module)

- **Syntax:** `ansible <host_pattern> -i <inventory> -m ping`
- **What it does:** Connects via SSH, verifies Python works on target nodes, and returns `pong`. *(Not ICMP ping!)*
- **Example:**
```bash
ansible all -i inventory.ini -m ping
```
- **Expected Output (Illustrative):**
```text
web01 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

## 4. Gather System Facts (`setup` Module)

- **Syntax:** `ansible <host_pattern> -i <inventory> -m setup [-a "filter=<pattern>"]`
- **What it does:** Collects OS, IP, CPU, memory, and disk facts from managed nodes (similar to Puppet Facter).
- **Example:**
```bash
ansible web01 -i inventory.ini -m setup -a "filter=ansible_os_family"
```
- **Expected Output (Illustrative):**
```text
web01 | SUCCESS => {
    "ansible_facts": {
        "ansible_os_family": "Debian"
    },
    "changed": false
}
```

---

## 5. Install Packages via Ad-Hoc Command (`apt` / `yum` / `package`)

- **Syntax:** `ansible <group> -i <inventory> -b -m <module> -a "name=<pkg> state=present"` (`-b` = `--become` / sudo)
- **What it does:** Installs or removes packages idempotently on Ubuntu (`apt`), CentOS/RHEL (`yum`/`dnf`), or cross-OS (`package`).
- **Example:**
```bash
# Ubuntu
ansible webservers -i inventory.ini -b -m apt -a "name=nginx state=present update_cache=yes"

# CentOS / RHEL
ansible webservers -i inventory.ini -b -m dnf -a "name=nginx state=present"
```
- **Expected Output (Illustrative):**
```text
web01 | CHANGED => {
    "changed": true,
    "cache_updated": true
}
```

---

## 6. Manage Services (`service` Module)

- **Syntax:** `ansible <group> -i <inventory> -b -m service -a "name=<svc> state=started enabled=yes"`
- **What it does:** Starts, stops, restarts, or enables services at boot.
- **Example:**
```bash
ansible webservers -i inventory.ini -b -m service -a "name=nginx state=started enabled=yes"
```
- **Expected Output (Illustrative):**
```text
web01 | CHANGED => {
    "changed": true,
    "enabled": true,
    "name": "nginx",
    "state": "started"
}
```

---

## 7. Copy Files and Manage Directories (`copy`, `file`)

- **Syntax:** `ansible <group> -i <inventory> -b -m copy -a "src=<local> dest=<remote> mode=0644"`
- **What it does:** Copies files from Control Node to Managed Nodes with permissions.
- **Example:**
```bash
ansible webservers -i inventory.ini -b -m copy -a "content='Hello INT333' dest=/tmp/hello.txt mode=0644"
```
- **Expected Output (Illustrative):**
```text
web01 | CHANGED => {
    "changed": true,
    "dest": "/tmp/hello.txt",
    "md5sum": "8a4f..."
}
```

---

## 8. Run Shell Commands (`command` vs `shell`)

- **Syntax:** `ansible <group> -i <inventory> -m command -a "<cmd>"`
- **What it does:** `command` executes binaries directly (safer, no shell pipes `|` or `$VARS`); `shell` invokes `/bin/sh` when pipes or redirects are needed.
- **Example:**
```bash
ansible all -i inventory.ini -m command -a "uptime"
ansible all -i inventory.ini -m shell -a "df -h | grep '/$'"
```
- **Expected Output (Illustrative):**
```text
web01 | CHANGED | rc=0 >>
 12:05:11 up 24 min,  1 user,  load average: 0.08, 0.05, 0.01
```

---

## 9. Read Module Documentation (`ansible-doc`)

- **Syntax:** `ansible-doc <module_name>` (e.g., `ansible-doc copy`)
- **What it does:** Opens offline documentation and YAML examples for any installed Ansible module.
- **Example:**
```bash
ansible-doc -s apt
```
- **Expected Output (Illustrative):**
```text
- name: Manages apt-packages
  apt:
      name:                  # A list of package names...
      state:                 # Indicates the desired package state...
```
