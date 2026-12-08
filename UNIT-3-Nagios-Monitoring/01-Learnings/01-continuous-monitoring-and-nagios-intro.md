# Continuous Monitoring and Introduction to Nagios

## 1. Continuous Monitoring

**Continuous Monitoring** is the ongoing process of collecting, analyzing, and alerting on the health, availability, performance, and security metrics of servers, networks, databases, and applications in real time.

### Importance
- Modern deployments happen frequently; a bad update can silently take down an API or fill up a disk.
- Catching CPU spikes, memory leaks, or HTTP 500 errors early prevents full production outages.

### Key Benefits
- **Faster Incident Detection (Low MTTD):** Alerts fire within seconds/minutes instead of waiting for users to complain.
- **Reduced Downtime:** Automated alerts and event handlers help resolve failures quickly.
- **Capacity Planning:** Historical CPU, RAM, and disk trends show when servers need scaling.
- **SLA Compliance:** Verifies uptime targets (e.g., 99.9%) with measurable availability reports.

---

## 2. Introduction to Nagios

**Nagios** (originally NetSaint, created by Ethan Galstad) is one of the oldest and most widely used open-source monitoring systems in DevOps.

- **Nagios Core:** Free, open-source monitoring engine and basic CGI web interface.
- **Nagios XI:** Commercial enterprise edition built on top of Nagios Core with wizards, dashboards, and graphing.

### Key Features
- Monitors **network services** (HTTP, HTTPS, SSH, SMTP, DNS, MySQL) and **host resources** (CPU load, disk usage, memory, processes).
- **Plugin-based extensibility:** Anything you can check with a Bash/Python script can become a Nagios check.
- **Flexible alerting:** Notifications via email, Slack, SMS, or custom scripts.
- **Escalations & Downtime scheduling:** Prevents alert fatigue during planned maintenance.
- **Web Interface:** View live host/service status, logs, downtime, and comments.

---

## 3. Nagios Architecture

Nagios uses a **central scheduler + plugin** architecture. The Nagios Core daemon itself does not know how to check HTTP or disk space—it delegates every check to external **plugins**.

```mermaid
flowchart TB
    NC["Nagios Core Engine (Scheduler + State Machine)"]
    WEB["Apache Web Server + CGI Web UI"]
    CFG["Config Files (nagios.cfg, hosts, services)"]
    PLG["Local Plugins (check_http, check_ping, check_ssh)"]
    NRPE["NRPE / NCPA Agent (Remote Linux Host)"]
    REM["Remote Server Resources (Disk, CPU, Load, Logs)"]
    ALERT["Notifications (Email / Webhook / Script)"]

    CFG --> NC
    NC --> WEB
    NC -- "Direct Network Checks" --> PLG
    NC -- "Remote Checks via check_nrpe (Port 5666)" --> NRPE
    NRPE --> REM
    NC -- "On HARD State Change" --> ALERT
```

- **Active Checks:** Nagios Core triggers plugins on a schedule (e.g., every 5 minutes).
- **Passive Checks:** External tools send check results *to* Nagios.
- **Remote Monitoring Agents:**
  - **NRPE (Nagios Remote Plugin Executor):** Runs on port `5666` to execute plugins locally on remote Linux hosts (for private metrics like disk/RAM/CPU).
  - **NCPA (Nagios Cross-Platform Agent):** Newer REST-based agent for Linux, Windows, and macOS.

---

## Important Exam Points

1. Nagios Core is only a **scheduling and alerting engine**; actual checks are done by **plugins**.
2. **Active vs Passive checks:** Nagios initiates active checks; external apps submit passive checks.
3. **NRPE** listens on TCP port **5666** and allows Nagios to check internal metrics (disk, load, processes) on remote servers.
