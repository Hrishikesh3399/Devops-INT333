# Monitoring Web Servers, Simple Web Apps, and the Nagios Web Interface

## 1. Setting Up the Apache Web Server for Nagios UI

Nagios Core's web dashboard runs as **CGI scripts** served through **Apache (`apache2` on Ubuntu, `httpd` on CentOS/RHEL)**:
- `make install-webconf` creates `/etc/apache2/sites-available/nagios.conf` (or `/etc/httpd/conf.d/nagios.conf`).
- Apache requires `mod_cgi` (or `mod_cgid`) and `mod_rewrite` enabled.
- Access is protected by Basic HTTP Authentication stored in `htpasswd.users` (commonly user `nagiosadmin`).
- Users access the dashboard at `http://<NAGIOS_SERVER_IP>/nagios`.

---

## 2. Monitoring Web Servers and Deploying a Simple Web Application

When monitoring a web server (Apache or Nginx) hosting a simple web application:

1. **Host Alive Check (`check-host-alive`):** Verifies the VM/server responds to ICMP ping.
2. **HTTP Availability & Content Check (`check_http`):**
   - Verifies TCP port 80/443 responds with `HTTP 200 OK`.
   - Can match an expected string in the HTML body (`-s "Welcome"`), catching broken pages even if Apache returns 200.
   - Measures response time (`-w 2 -c 5` for warning at 2s, critical at 5s).
3. **Process / Port Check (`check_tcp` / `check_procs`):** Ensures the `nginx` or `apache2` daemon is running.
4. **Log Monitoring:** Custom Bash/Python plugins (or `check_logfiles`) scan `/var/log/nginx/error.log` or `/var/log/apache2/error.log` for `500` errors or fatal messages.

### Example Simple Web App + Monitoring Check
Deploy a small static/HTML app in `/var/www/webapp/index.html` (served on port 8080 or `/app`), then configure Nagios:
```cfg
define service {
    use                     generic-service
    host_name               localhost
    service_description     Simple WebApp Content Check
    check_command           check_http!-p 80 -u /app/ -s "INT333 Web App" -w 2 -c 5
}
```

---

## 3. Using the Nagios Web Interface

Inside the Nagios Web UI (`http://<NAGIOS_IP>/nagios`), the left sidebar provides key operational views:

### A. Hosts & Services
- **Hosts:** Shows `UP`, `DOWN`, or `UNREACHABLE` status for every server.
- **Services:** Shows `OK` (green), `WARNING` (yellow), `CRITICAL` (red), `UNKNOWN` (orange), and `PENDING` (grey).
- **Unhandled Problems:** Quickly filters outages that haven't been acknowledged yet.

### B. Host/Service Information Page
Clicking any host or service opens its detail view showing:
- Current state & **State Type** (`SOFT` or `HARD`), attempt count (e.g., `1/3` or `3/3`).
- Status Information (plugin output) & Performance Data.
- Last Check Time & Next Scheduled Check.
- Quick action links under **Host/Service Commands**:
  - *Re-schedule the next check* (force immediate check)
  - *Acknowledge this problem* (stops repeated alerts while fixing)

### C. Managing Downtimes
- **Scheduled Downtime:** Used before planned maintenance (OS patching, server reboot).
- Click **System -> Downtime** or **Schedule downtime for this host/service**, set Start/End time and Fixed/Flexible mode.
- Nagios still runs checks during downtime, **suppressing alert notifications** and marking downtime in SLA reports.

### D. Managing Comments
- Click **Add a new comment** on a host/service (or **System -> Comments**) to leave notes for teammates (e.g., *"Restarted nginx after cert renewal - RollNo 21"*).
- Persistent comments remain across Nagios restarts until manually deleted.

---

## Important Exam Points

1. `check_http` can verify not just port connectivity, but also HTTP status codes, response latency (`-w`/`-c`), SSL cert expiry (`-C`), and body text (`-s`).
2. **Scheduled Downtime** suppresses notifications during maintenance without hiding monitoring data.
3. **Acknowledging** a Critical problem silences repeat notifications and attaches an author comment until the service recovers.
