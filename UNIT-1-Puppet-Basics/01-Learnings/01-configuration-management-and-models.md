# Configuration Management and Pull vs Push Models

## 1. What is Configuration Management?

**Configuration Management (CM)** is the practice of systematically tracking, maintaining, and automating the desired state of servers, software packages, configuration files, users, and running services across an infrastructure.

Instead of manually SSH-ing into 50 servers to install Nginx or edit `/etc/ssh/sshd_config`, you define the desired state once in code, and the tool makes every server match that state.

### Key Goals
- **Consistency:** Every environment (dev, staging, prod) has identical software versions and configs.
- **Repeatability:** Rebuilding a crashed server takes minutes instead of hours.
- **Idempotency:** Running the same configuration 1 time or 100 times produces the exact same end state without breaking anything.
- **Drift Remediation:** If someone manually edits a file on a server, CM detects the drift and restores the expected config.

---

## 2. Configuration Management System (CMS)

A **Configuration Management System (CMS)** is the complete tooling platform (server, agents, inventory, templates, version control, and reporting) used to automate infrastructure configuration.

Popular CMS tools include:
- **Puppet** (Pull-based, declarative DSL)
- **Chef** (Pull-based, Ruby DSL)
- **Ansible** (Push-based, YAML, agentless)
- **SaltStack** (Supports both push and pull)

---

## 3. Pull Model vs Push Model

### Pull Model (e.g., Puppet, Chef)
- Each managed node runs an **agent daemon**.
- At a scheduled interval (Puppet default: every **30 minutes**), the agent wakes up, sends system facts to the central server, pulls down its compiled configuration (**catalog**), and applies changes locally.
- **Pros:** Scales well to thousands of servers; automatic drift correction; new nodes configure themselves once registered.
- **Cons:** Requires installing and maintaining an agent on every target machine; changes are not always instant unless triggered manually.

### Push Model (e.g., Ansible)
- A central **control node** connects outward to managed nodes (usually over SSH or WinRM) and pushes configuration tasks directly.
- No permanent agent runs on managed nodes.
- **Pros:** Simple setup; immediate execution when you run a playbook; no agent overhead.
- **Cons:** Control node needs network/SSH reachability to every target; harder to enforce continuous drift correction without a scheduler like AWX/cron.

```mermaid
flowchart LR
    subgraph Pull["Pull Model (Puppet)"]
        direction LR
        PM["Puppet Master / Server"]
        PA["Puppet Agent (Managed Node)"]
        PA -- "1. Sends Facts & Requests Catalog" --> PM
        PM -- "2. Returns Compiled Catalog" --> PA
    end

    subgraph Push["Push Model (Ansible)"]
        direction LR
        AC["Ansible Control Node"]
        MN["Managed Node (No Agent)"]
        AC -- "1. Pushes Tasks over SSH" --> MN
        MN -- "2. Returns Execution Status" --> AC
    end
```

### Quick Comparison Table

| Feature | Pull Model (Puppet) | Push Model (Ansible) |
| :--- | :--- | :--- |
| Agent required on nodes? | Yes (`puppet-agent`) | No (uses SSH / Python) |
| Who initiates updates? | Target node (agent) | Control node |
| Default drift correction | Built-in (every 30 mins) | Manual or scheduled externally |
| Transport | HTTPS (port 8140) with SSL certs | SSH (port 22) / WinRM |
| Language style | Puppet DSL (declarative) | YAML |

---

## Important Exam Points

1. **Idempotency** means applying a configuration multiple times results in the same state and only triggers changes when the current state differs from the desired state.
2. **Configuration drift** happens when manual hotfixes cause servers to diverge from their baseline config; pull-based tools automatically fix drift on the next agent run.
3. Know the architectural difference between **Pull** (agent pulls catalog from Master) and **Push** (control node pushes commands over SSH).
