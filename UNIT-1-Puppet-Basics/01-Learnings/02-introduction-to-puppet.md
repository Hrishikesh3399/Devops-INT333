# Introduction to Puppet

## 1. What is Puppet?

**Puppet** is an open-source **Configuration Management System** created by Luke Kanies (Puppet Labs, 2005). It uses a **declarative domain-specific language (Puppet DSL)** to define the desired state of infrastructure across Linux, macOS, and Windows systems.

In a declarative approach, you describe **what** the final state should look like (for example: "package `nginx` must be installed and service `nginx` must be running"), rather than writing step-by-step shell commands (`apt install`, `systemctl start`).

### Editions
- **Open Source Puppet (Puppet OSS):** Free core platform including Puppet Server, Puppet Agent, Facter, and Hiera.
- **Puppet Enterprise (PE):** Commercial version adding a web console, RBAC, orchestrator, and enterprise support.

> **Version Note:** Puppet 7 and Puppet 8 are the modern releases. Earlier tutorials (Puppet 5/6) used `puppet master` commands; modern versions use **`puppetserver`** and **`puppetserver ca`** for server and certificate management.

---

## 2. Why Puppet?

1. **Cross-Platform Abstraction:** The same `package` or `service` resource works on Ubuntu (`apt`/`systemd`), CentOS (`yum`/`dnf`), and Windows without rewriting OS-specific scripts.
2. **Idempotent Execution:** Puppet checks the current state before making any change, so running manifests repeatedly is safe.
3. **Scalability:** Because agents pull compiled catalogs independently, a Puppet Server setup can manage thousands of nodes.
4. **Mature Ecosystem (Puppet Forge):** Thousands of pre-built modules (Apache, Nginx, MySQL, Firewall) save time in production.
5. **Dry-Run Support (`--noop`):** You can preview what Puppet *would* change before touching production servers.
6. **Automatic Drift Correction:** The agent re-checks the node every 30 minutes and fixes unauthorized manual edits.

---

## 3. Declarative vs Imperative Example

Suppose you want to ensure user `devops` exists.

**Imperative (Shell Script):**
```bash
# Fails if user already exists unless wrapped in if-checks
useradd -m -s /bin/bash devops
```

**Declarative (Puppet Manifest):**
```puppet
user { 'devops':
  ensure     => present,
  managehome => true,
  shell      => '/bin/bash',
}
```
If user `devops` does not exist, Puppet creates it. If it already exists with the right shell, Puppet does nothing.

---

## Important Exam Points

- Puppet is **declarative** (states the desired outcome) and **model-driven**.
- Puppet uses **Resource Abstraction Layer (RAL)** so one resource type (`package`, `service`, `user`, `file`) adapts to the underlying OS automatically.
- Know why Puppet is preferred over raw shell scripts: idempotency, OS abstraction, drift prevention, and centralized reporting.
