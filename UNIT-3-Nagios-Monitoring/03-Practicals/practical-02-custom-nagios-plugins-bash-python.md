# Practical 2: Create Custom Nagios Plugins Using Bash and Python

## Aim

To write custom Nagios monitoring plugins in both Bash and Python, test their exit codes (`0`, `1`, `2`, `3`) from the command line, and integrate them into Nagios Core.

---

## Requirements

- Linux VM with Nagios Core installed and running (`/usr/local/nagios/`)
- Bash and Python 3 (`python3 --version`)
- `sudo` privileges

---

## Theory

Any executable script can serve as a Nagios plugin as long as it follows two rules:
1. Prints a single concise status line to `STDOUT` (e.g., `OK - ... | metric=value`).
2. Exits with a valid Nagios return code: `0` (OK), `1` (WARNING), `2` (CRITICAL), or `3` (UNKNOWN).

Custom plugins are useful when built-in plugins don't cover application-specific checks—such as checking free memory percentage, counting error lines in an app log, or verifying a JSON health endpoint.

---

## Procedure

### Step 1: Write a Custom Bash Plugin (`check_mem_custom.sh`)
Monitor available RAM percentage and return `WARNING` or `CRITICAL` when free memory drops below thresholds.

### Step 2: Write a Custom Python Plugin (`check_error_log.py`)
Scan a web server/application log file for `ERROR` or `500` occurrences and return `OK`, `WARNING`, or `CRITICAL`.

### Step 3: Set Executable Permissions and Test Manually
Use `chmod +x` and run both scripts directly, checking `$?`.

### Step 4: Register Commands and Services in Nagios
Define commands in `commands.cfg` and services in `localhost.cfg`.

### Step 5: Validate and Reload Nagios
Run `nagios -v`, restart `nagios`, and inspect the new services in the Web UI.

---

## Commands and Configuration

### 1. Custom Bash Plugin (`/usr/local/nagios/libexec/check_mem_custom.sh`)

```bash
#!/usr/bin/env bash
# Usage: check_mem_custom.sh <warn_used_pct> <crit_used_pct>

WARN=${1:-80}
CRIT=${2:-90}

if ! [[ "$WARN" =~ ^[0-9]+$ && "$CRIT" =~ ^[0-9]+$ ]]; then
  echo "UNKNOWN - Thresholds must be integers"
  exit 3
fi

USED_PCT=$(free | awk '/Mem:/ {printf("%.0f", $3/$2 * 100)}')

if [ "$USED_PCT" -ge "$CRIT" ]; then
  echo "MEMORY CRITICAL - ${USED_PCT}% RAM used | mem_used=${USED_PCT}%;${WARN};${CRIT};0;100"
  exit 2
elif [ "$USED_PCT" -ge "$WARN" ]; then
  echo "MEMORY WARNING - ${USED_PCT}% RAM used | mem_used=${USED_PCT}%;${WARN};${CRIT};0;100"
  exit 1
else
  echo "MEMORY OK - ${USED_PCT}% RAM used | mem_used=${USED_PCT}%;${WARN};${CRIT};0;100"
  exit 0
fi
```

### 2. Custom Python Plugin (`/usr/local/nagios/libexec/check_error_log.py`)

```python
#!/usr/bin/env python3
import os
import sys

if len(sys.argv) < 4:
    print("UNKNOWN - Usage: check_error_log.py <log_path> <warn_count> <crit_count>")
    sys.exit(3)

log_path = sys.argv[1]
warn_threshold = int(sys.argv[2])
crit_threshold = int(sys.argv[3])

if not os.path.exists(log_path):
    print(f"UNKNOWN - Log file not found: {log_path}")
    sys.exit(3)

try:
    with open(log_path, "r", encoding="utf-8", errors="ignore") as f:
        lines = f.readlines()[-200:]  # Inspect last 200 lines
    error_count = sum(1 for line in lines if "ERROR" in line or " 500 " in line)
except Exception as exc:
    print(f"UNKNOWN - Failed to read log: {exc}")
    sys.exit(3)

perf = f"errors={error_count};{warn_threshold};{crit_threshold};0"
if error_count >= crit_threshold:
    print(f"LOG CRITICAL - {error_count} error(s) in recent log | {perf}")
    sys.exit(2)
elif error_count >= warn_threshold:
    print(f"LOG WARNING - {error_count} error(s) in recent log | {perf}")
    sys.exit(1)
else:
    print(f"LOG OK - {error_count} error(s) in recent log | {perf}")
    sys.exit(0)
```

### 3. Permissions & Manual CLI Testing

```bash
sudo chmod +x /usr/local/nagios/libexec/check_mem_custom.sh
sudo chmod +x /usr/local/nagios/libexec/check_error_log.py

# Test Bash plugin
/usr/local/nagios/libexec/check_mem_custom.sh 75 90
echo "Exit code: $?"

# Create a sample log file and test Python plugin
echo -e "INFO startup complete\nERROR database timeout" | sudo tee /tmp/webapp.log > /dev/null
/usr/local/nagios/libexec/check_error_log.py /tmp/webapp.log 1 3
echo "Exit code: $?"
```

### 4. Register in Nagios (`commands.cfg` and `localhost.cfg`)

Append to `/usr/local/nagios/etc/objects/commands.cfg`:

```cfg
define command {
    command_name    check_mem_custom
    command_line    $USER1$/check_mem_custom.sh $ARG1$ $ARG2$
}

define command {
    command_name    check_error_log
    command_line    $USER1$/check_error_log.py $ARG1$ $ARG2$ $ARG3$
}
```

Append to `/usr/local/nagios/etc/objects/localhost.cfg`:

```cfg
define service {
    use                     generic-service
    host_name               localhost
    service_description     Custom Memory Usage
    check_command           check_mem_custom!80!90
}

define service {
    use                     generic-service
    host_name               localhost
    service_description     WebApp Error Log Check
    check_command           check_error_log!/tmp/webapp.log!1!3
}
```

Validate and restart Nagios:

```bash
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
sudo systemctl restart nagios
```

---

## Expected Output

*(Illustrative output)*

```text
$ /usr/local/nagios/libexec/check_mem_custom.sh 75 90
MEMORY OK - 34% RAM used | mem_used=34%;75;90;0;100
Exit code: 0

$ /usr/local/nagios/libexec/check_error_log.py /tmp/webapp.log 1 3
LOG WARNING - 1 error(s) in recent log | errors=1;1;3;0
Exit code: 1
```

---

## Result

Custom Nagios monitoring plugins were developed in Bash and Python, verified with standard Nagios exit codes (`0`–`3`), registered in `commands.cfg` and `localhost.cfg`, and displayed as live services in Nagios Core.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `(Return code of 126 is out of bounds - plugin may not be executable)` | Missing execute permission | Run `sudo chmod +x /usr/local/nagios/libexec/<script>`. |
| `(No output on stdout) stderr: /usr/bin/env: 'python3\r'` | Windows CRLF line endings | Convert line endings using `sed -i 's/\r$//' <script>`. |
| Plugin works as root but fails under Nagios | `nagios` user lacks read permission on log file | Ensure the target log file is readable by user `nagios` (`chmod 644` or group read). |
