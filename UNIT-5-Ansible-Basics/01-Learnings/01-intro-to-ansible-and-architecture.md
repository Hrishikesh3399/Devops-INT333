# Introduction to Ansible and Architecture

## 1. What is Ansible?

**Ansible** is an open-source IT automation and **configuration management** tool originally created by Michael DeHaan (2012) and acquired by **Red Hat** in 2015. It automates software provisioning, configuration management, application deployment, and orchestration.

### Why Ansible Fits Modern Infrastructure Management
- **Agentless:** No special daemon needs to be installed on managed servers (unlike Puppet Agent). It uses standard **OpenSSH** (Linux) and **WinRM** (Windows).
- **Push-Based:** Changes are pushed immediately from the Control Node to Managed Nodes.
- **Human-Readable YAML:** Playbooks read like clean documentation—no custom DSL or Ruby required.
- **Idempotent Modules:** Built-in modules safely check state before applying changes.
- **Ephemeral & Cloud-Ready:** Works smoothly with dynamic cloud VMs (AWS EC2, Azure, GCP) and containers where installing agents is undesirable.

---

## 2. Ansible and Red Hat

Red Hat actively sponsors Ansible and splits the ecosystem into:
- **Ansible Core (`ansible-core`):** The minimal CLI engine, inventory parser, and core builtin modules.
- **Ansible Community Package (`ansible`):** `ansible-core` bundled with 100+ community collections (AWS, Azure, Docker, Kubernetes).
- **Red Hat Ansible Automation Platform (AAP) / AWX:** Enterprise web UI, RBAC, scheduling, and REST API (AWX is the upstream open-source project behind AAP's controller).

---

## 3. How Ansible Works and Architecture

```mermaid
flowchart LR
    subgraph CN["Control Node (Linux/macOS with Python + Ansible)"]
        CFG["ansible.cfg"]
        INV["Inventory (hosts / dynamic)"]
        PB["Playbooks / Ad-Hoc Commands"]
        MOD["Modules & Plugins"]
    end

    subgraph MN["Managed Nodes (No Ansible Agent Required)"]
        N1["Web Server 1 (SSH + Python 3)"]
        N2["Web Server 2 (SSH + Python 3)"]
        DB["DB Server (SSH + Python 3)"]
    end

    PB --> MOD
    INV --> CN
    CN -- "1. Push Python Module over SSH" --> N1
    CN -- "1. Push Python Module over SSH" --> N2
    CN -- "1. Push Python Module over SSH" --> DB
    N1 -- "2. Execute & Remove Temp Module -> Return JSON" --> CN
```

### Core Components
1. **Control Node:** Any Linux/macOS machine (or WSL on Windows) where Ansible is installed and commands are run. *(Windows cannot act as a native Control Node.)*
2. **Managed Nodes:** Target servers/network devices managed by Ansible. They only need **SSH** and **Python 3** (no Ansible installation required).
3. **Inventory:** List of managed hosts grouped by role (`[webservers]`, `[databases]`).
4. **Modules:** Small Python/PowerShell scripts pushed over SSH, executed remotely, and deleted immediately after returning JSON results (`ok`, `changed`, `failed`).
5. **Plugins:** Extend Ansible functionality (connection plugins like `ssh`/`local`, callback plugins, lookup plugins).

---

## Important Exam Points

1. Ansible is **agentless** and uses a **push model** over **SSH (port 22)** for Linux and **WinRM** for Windows.
2. A **Control Node** must be Linux/UNIX (Python); **Managed Nodes** only need SSH and Python (or raw mode for network gear).
3. Red Hat provides **Ansible Automation Platform (AAP)** commercially and **AWX** as its open-source upstream web controller.
