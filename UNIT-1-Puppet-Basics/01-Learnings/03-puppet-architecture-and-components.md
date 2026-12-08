# Puppet Architecture and Core Components

## 1. Puppet Architecture Overview

Puppet follows a **Client–Server (Agent–Master)** pull architecture over HTTPS (TCP port **8140**).

```mermaid
sequenceDiagram
    participant F as Facter (on Client)
    participant A as Puppet Agent (Client)
    participant CA as Certificate Authority (Master)
    participant M as Puppet Master / Server

    Note over A,CA: Initial Setup (One-time SSL Trust)
    A->>CA: Generate CSR & Send to Master
    CA-->>A: Admin signs cert; Signed Cert returned

    Note over A,M: Regular Run (Every 30 mins)
    A->>F: Collect system facts (OS, IP, RAM)
    F-->>A: Return facts key-value pairs
    A->>M: Send Facts + Request Catalog
    M->>M: Compile Manifests + Templates + Hiera
    M-->>A: Return JSON Catalog
    A->>A: Apply Catalog locally (RAL)
    A->>M: Send Execution Report
```

---

## 2. Core Puppet Components

### A. Puppet Master (Puppet Server)
- The central control server that stores all **manifests**, **modules**, **files**, and **templates**.
- Compiles the node-specific **catalog** (a JSON representation of all resources and dependencies for that client).
- Runs on JVM (`puppetserver` service) and listens on **port 8140**.

### B. Puppet Clients (Managed Nodes)
- The target servers (web servers, database servers, VMs) managed by Puppet.
- Each client needs a unique **certname** (usually its FQDN, like `web01.example.local`).

### C. Puppet Agent
- Lightweight background service (`puppet` daemon) running on every Puppet client.
- Responsibilities:
  1. Requests and stores SSL certificates from the Master.
  2. Runs **Facter** to gather system details.
  3. Sends facts to the Master and fetches the compiled catalog.
  4. Uses providers to enforce the catalog on the local OS.
  5. Sends a status report back to the Master.

### D. Facter
- Puppet's system inventory tool that collects **facts** (OS family, IP address, hostname, CPU count, memory, uptime) as key-value pairs.
- Facts let manifests adapt dynamically (e.g., installing `apache2` on Debian/Ubuntu vs `httpd` on RHEL/CentOS).

### E. Certificate Authority (CA)
- Built into the Puppet Master to secure all communication using **mutual TLS (mTLS)**.
- Flow:
  1. Agent generates a private key and a **Certificate Signing Request (CSR)**.
  2. Master admin inspects pending CSRs (`puppetserver ca list`) and signs trusted nodes (`puppetserver ca sign --certname <node>`).
  3. Only signed clients can fetch catalogs from the Master.

### F. Catalog and Reports
- **Catalog:** Compiled desired-state graph sent from Master to Agent.
- **Report:** Summary sent back by the Agent showing which resources changed, failed, or stayed unchanged.

---

## 3. Standalone Mode (Masterless Puppet)

Puppet can also run locally without a Puppet Master using `puppet apply`:
- Useful for **development in isolation**, testing on a local VM, or small setups.
- The `puppet apply` command compiles and applies local `.pp` manifest files directly on the machine.

---

## Important Exam Points

- **Default Port:** Puppet Master listens on TCP **8140**.
- **Default Run Interval:** Puppet Agent checks in every **30 minutes** (`runinterval = 30m`).
- **Role of Facter:** Collects system facts before catalog compilation so the Master knows the client's OS and hardware state.
- **Role of CA:** Authenticates both Master and Agent using X.509 SSL certificates before any catalog is exchanged.
