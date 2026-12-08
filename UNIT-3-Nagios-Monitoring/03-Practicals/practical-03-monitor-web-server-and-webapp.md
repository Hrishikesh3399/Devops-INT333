# Practical 3: Monitor Web Server, Simple Web Application, and Use Nagios Web UI

## Aim

To deploy a simple web application on Nginx (or Apache), configure Nagios Core to monitor the web server, HTTP response, and logs, and manage hosts, services, downtimes, and comments in the Nagios Web Interface.

---

## Requirements

- Linux VM with Nagios Core running on Apache (`port 80`)
- Nginx installed (configured on port `8080` so it does not clash with Nagios Apache on port `80`, or a separate web server VM on port `80`)
- `sudo` privileges and browser access to `http://<NAGIOS_IP>/nagios`

---

## Theory

Web server monitoring involves checking both **availability** (is the TCP port open and returning HTTP 200?) and **content/health** (does the page contain the expected application banner, and are logs free of `500` errors?).

Once monitored in Nagios Core, operators use the **Nagios Web Interface** to inspect Host/Service Information, schedule **Downtimes** before maintenance, post **Comments**, and verify **Soft -> Hard** state transitions when simulating a failure.

---

## Procedure

### Step 1: Deploy a Simple Web Application on Nginx (Port 8080)
Install Nginx, create a custom HTML app at `/var/www/int333-app/index.html`, and bind Nginx to port `8080`.

### Step 2: Configure Nagios Service Checks for the Web App and Nginx Logs
Add `check_http` (port `8080`, string match, latency thresholds) and the custom Python log check from Practical 2 targeting `/var/log/nginx/error.log`.

### Step 3: Validate Config and Restart Nagios
Run `nagios -v` and restart `nagios`.

### Step 4: Inspect and Manage in the Nagios Web Interface
1. Open `http://<NAGIOS_IP>/nagios` -> **Services**.
2. Click `INT333 Simple WebApp` -> review **Service State Information** (status, state type `HARD`, check latency).
3. Click **Add a new comment** and save an operator note.
4. Click **Schedule downtime for this service** for a 10-minute maintenance window.
5. Stop `nginx` temporarily (`sudo systemctl stop nginx`) and observe the transition from `SOFT CRITICAL (1/3)` -> `HARD CRITICAL (3/3)`, then restart `nginx` to verify recovery (`HARD OK`).

---

## Commands and Configuration

### 1. Deploy the Simple Web App on Nginx (Port 8080)

```bash
sudo apt update && sudo apt install -y nginx
sudo mkdir -p /var/www/int333-app

cat << 'EOF' | sudo tee /var/www/int333-app/index.html
<!DOCTYPE html>
<html>
<head><title>INT333 Demo App</title></head>
<body>
  <h1>INT333 DevOps Web Application</h1>
  <p>Status: Healthy</p>
</body>
</html>
EOF

cat << 'EOF' | sudo tee /etc/nginx/sites-available/int333-app
server {
    listen 8080 default_server;
    root /var/www/int333-app;
    index index.html;
    server_name _;
    location / {
        try_files $uri $uri/ =404;
    }
}
EOF

sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -sf /etc/nginx/sites-available/int333-app /etc/nginx/sites-enabled/int333-app
sudo nginx -t
sudo systemctl restart nginx
curl -s http://localhost:8080/
```

### 2. Add Web Server & Log Checks to Nagios

In `/usr/local/nagios/etc/objects/commands.cfg`, ensure `check_http_custom` is defined:

```cfg
define command {
    command_name    check_http_custom
    command_line    $USER1$/check_http -I $HOSTADDRESS$ -p $ARG1$ -u $ARG2$ -s $ARG3$ -w 2 -c 5
}
```

In `/usr/local/nagios/etc/objects/localhost.cfg`:

```cfg
define service {
    use                     generic-service
    host_name               localhost
    service_description     INT333 Simple WebApp
    check_command           check_http_custom!8080!/!"INT333 DevOps Web Application"
    max_check_attempts      3
    check_interval          1
    retry_interval          1
}

define service {
    use                     generic-service
    host_name               localhost
    service_description     Nginx Error Log Monitor
    check_command           check_error_log!/var/log/nginx/error.log!1!5
}
```

*(Ensure `/var/log/nginx/error.log` is readable by `nagios` user, or add `nagios` to the `adm` group: `sudo usermod -a -G adm nagios`.)*

Validate and restart:

```bash
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
sudo systemctl restart nagios
```

### 3. Simulate Outage to Observe Soft/Hard State in Web UI

```bash
# Stop Nginx and watch Nagios Web UI transition 1/3 -> 2/3 -> 3/3 HARD CRITICAL
sudo systemctl stop nginx

# After observing CRITICAL in Web UI, bring Nginx back up:
sudo systemctl start nginx
```

---

## Expected Output

*(Illustrative output)*

```text
$ /usr/local/nagios/libexec/check_http -I 127.0.0.1 -p 8080 -u / -s "INT333 DevOps Web Application" -w 2 -c 5
HTTP OK: HTTP/1.1 200 OK - 278 bytes in 0.002 second response time |time=0.002104s;2.000000;5.000000;0.000000 size=278B;;;0
```

In the Nagios Web UI (`Services`):
- `INT333 Simple WebApp`: **OK** (green) when Nginx is running; shifts to **CRITICAL (SOFT 1/3 -> HARD 3/3)** when Nginx is stopped, and back to **OK** when restarted.
- Comments and Scheduled Downtime icons appear next to the service row once added through the UI.

---

## Result

A simple web application was deployed on Nginx, monitored via Nagios HTTP and log checks, and managed through the Nagios Web Interface using Host/Service views, Comments, Downtimes, and Soft/Hard outage simulation.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `nginx: [emerg] bind() to 0.0.0.0:80 failed` | Apache (for Nagios UI) already uses port 80 | Configure Nginx test site on port `8080` or run Nginx on a separate VM. |
| `HTTP CRITICAL: String 'INT333...' not found on 'http://...'` | Wrong `-u` URI or text mismatch | Test `curl http://localhost:8080/` and match exact string in `-s`. |
| Web UI says `Error: Could not stat() command file` when adding comment/downtime | `nagios.cmd` permissions or `check_external_commands=1` missing | Verify `check_external_commands=1` in `nagios.cfg` and `www-data` is in `nagcmd` group. |
