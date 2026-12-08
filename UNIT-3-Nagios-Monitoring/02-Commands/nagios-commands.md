# Nagios Monitoring – Command Reference

> **Note:** Source-compiled Nagios installs binaries in `/usr/local/nagios/bin/` and plugins in `/usr/local/nagios/libexec/`. Ubuntu `apt` installs (`nagios4`) place configs in `/etc/nagios4/` and plugins in `/usr/lib/nagios/plugins/`.
> All sample outputs shown below are **illustrative**.

---

## 1. Verify Nagios Configuration

- **Syntax:** `sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg`
- **What it does:** Parses all Nagios object and main configuration files and reports syntax/logic errors before restarting the daemon.
- **Example:**
```bash
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```
- **Expected Output (Illustrative):**
```text
Nagios Core 4.5.2
Checking objects...
    Checked 8 services.
    Checked 1 hosts.
Total Warnings: 0
Total Errors:   0
Things look okay - No serious problems were detected during the pre-flight check
```

---

## 2. View Nagios Runtime Statistics (`nagiostats`)

- **Syntax:** `sudo /usr/local/nagios/bin/nagiostats`
- **What it does:** Prints summary stats about active/passive host and service checks, execution time, and latency.
- **Example:**
```bash
sudo /usr/local/nagios/bin/nagiostats
```
- **Expected Output (Illustrative):**
```text
Nagios Core 4.5.2
Status File:                        /usr/local/nagios/var/status.dat
Program Running Time:               0d 1h 12m 34s
Hosts Up/Down/Unreach:              2 / 0 / 0
Services Ok/Warn/Unk/Crit:          11 / 1 / 0 / 0
```

---

## 3. Create or Update Nagios Web UI User (`htpasswd`)

- **Syntax:** `sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users <username>` *(omit `-c` when adding a second user so existing users aren't overwritten)*
- **What it does:** Creates Basic Auth credentials for the Nagios Apache Web Interface.
- **Example:**
```bash
sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
```
- **Expected Output (Illustrative):**
```text
New password:
Re-type new password:
Adding password for user nagiosadmin
```

---

## 4. Test HTTP / Web Server (`check_http`)

- **Syntax:** `/usr/local/nagios/libexec/check_http -H <host> [-p <port>] [-u <uri>] [-s <expected_string>] [-w <warn_sec>] [-c <crit_sec>]`
- **What it does:** Checks web server response code, latency, and optional page content.
- **Example:**
```bash
/usr/local/nagios/libexec/check_http -H localhost -p 80 -u / -s "Welcome" -w 2 -c 5
echo "Exit Code: $?"
```
- **Expected Output (Illustrative):**
```text
HTTP OK: HTTP/1.1 200 OK - 612 bytes in 0.003 second response time |time=0.003142s;2.000000;5.000000;0.000000 size=612B;;;0
Exit Code: 0
```

---

## 5. Check Host Reachability (`check_ping`)

- **Syntax:** `/usr/local/nagios/libexec/check_ping -H <ip_or_host> -w <rta,pl%> -c <rta,pl%>`
- **What it does:** Pings a target host and checks round-trip time (ms) and packet loss (%).
- **Example:**
```bash
/usr/local/nagios/libexec/check_ping -H 127.0.0.1 -w 100.0,20% -c 500.0,60%
```
- **Expected Output (Illustrative):**
```text
PING OK - Packet loss = 0%, RTA = 0.04 ms|rta=0.041000ms;100.000000;500.000000;0.000000 pl=0%;20;60;0
```

---

## 6. Check SSH Service (`check_ssh`)

- **Syntax:** `/usr/local/nagios/libexec/check_ssh [-p <port>] <host>`
- **What it does:** Connects to TCP port 22 (or custom port) and verifies the SSH banner.
- **Example:**
```bash
/usr/local/nagios/libexec/check_ssh localhost
```
- **Expected Output (Illustrative):**
```text
SSH OK - OpenSSH_8.9p1 Ubuntu-3ubuntu0.6 (protocol 2.0) | time=0.004512s;;;0.000000;10.000000
```

---

## 7. Check Disk Usage and System Load (`check_disk`, `check_load`)

- **Syntax:**
  - `check_disk -w <free%> -c <free%> -p <mount_point>`
  - `check_load -w <1m,5m,15m> -c <1m,5m,15m>`
- **What it does:** Monitors free disk space and CPU load averages on the host.
- **Example:**
```bash
/usr/local/nagios/libexec/check_disk -w 20% -c 10% -p /
/usr/local/nagios/libexec/check_load -w 5.0,4.0,3.0 -c 10.0,6.0,4.0
```
- **Expected Output (Illustrative):**
```text
DISK OK - free space: / 18400 MB (75% inode=92%);| /=6100MB;19600;22050;0;24500
OK - load average: 0.18, 0.22, 0.19|load1=0.180;5.000;10.000;0; ...
```

---

## 8. Execute Remote Check via NRPE (`check_nrpe`)

- **Syntax:** `/usr/local/nagios/libexec/check_nrpe -H <remote_ip> -c <nrpe_command>`
- **What it does:** Contacts the NRPE daemon (port 5666) on a remote server to run a configured plugin locally on that host.
- **Example:**
```bash
/usr/local/nagios/libexec/check_nrpe -H <REMOTE_HOST_IP> -c check_load
```
- **Expected Output (Illustrative):**
```text
OK - load average: 0.12, 0.15, 0.14|load1=0.120;5.000;10.000;0; ...
```

---

## 9. Package Verification (`dpkg` / `rpm`) & Service Management

- **Syntax & Examples:**
```bash
# Ubuntu (apt-get / dpkg):
dpkg -l | grep nagios
sudo systemctl restart nagios apache2

# CentOS / RHEL (yum / rpm):
rpm -qa | grep nagios
sudo systemctl restart nagios httpd
```
- **Expected Output (Illustrative):**
```text
ii  nagios4            4.4.6-4      amd64        host/service/network monitoring and management system
ii  monitoring-plugins 2.3.1-1      all          Plugins for nagios compatible monitoring systems
```
