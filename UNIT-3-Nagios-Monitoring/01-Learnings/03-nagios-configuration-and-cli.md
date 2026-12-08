# Nagios Configuration and Command-Line Interfaces

## 1. Nagios Configuration Directory Structure

When compiled from source, Nagios lives in `/usr/local/nagios/`. (When installed via Ubuntu `apt`, configs are under `/etc/nagios4/` or `/etc/nagios3/`).

```text
/usr/local/nagios/
├── bin/
│   ├── nagios              # Main daemon binary
│   └── nagiostats          # Performance statistics CLI
├── etc/
│   ├── nagios.cfg          # Main configuration file
│   ├── cgi.cfg             # Web interface permissions & settings
│   ├── htpasswd.users      # Web UI login credentials
│   ├── resource.cfg        # Macros like $USER1$=/usr/local/nagios/libexec
│   └── objects/
│       ├── commands.cfg    # Command definitions calling plugins
│       ├── contacts.cfg    # Admin emails & contact groups
│       ├── timeperiods.cfg # 24x7, workhours schedules
│       ├── templates.cfg   # Reusable generic-host / generic-service templates
│       └── localhost.cfg   # Local machine host & service checks
└── libexec/                # Built-in and custom plugins (check_*)
```

---

## 2. Core Object Definitions

Nagios configurations use `define <object_type> { ... }` blocks:

### A. Host Definition
```cfg
define host {
    use                     linux-server
    host_name               webserver01
    alias                   Ubuntu Web Server
    address                 <WEB_SERVER_IP>
    max_check_attempts      3
    check_period            24x7
    contacts                nagiosadmin
}
```

### B. Command Definition (`commands.cfg`)
Maps a logical command name to a plugin binary and macros (`$HOSTADDRESS$`, `$ARG1$`):
```cfg
define command {
    command_name    check_http_port
    command_line    $USER1$/check_http -I $HOSTADDRESS$ -p $ARG1$ -u $ARG2$
}
```

### C. Service Definition
Links a `host_name` to a `check_command` (arguments separated by `!`):
```cfg
define service {
    use                     generic-service
    host_name               webserver01
    service_description     Web App HTTP Check
    check_command           check_http_port!80!/index.html
    max_check_attempts      3
    check_interval          5
    retry_interval          1
}
```

---

## 3. Nagios Command-Line Interfaces (CLI)

1. **Config Verification (`nagios -v`):**
   Always run this before restarting Nagios after editing `.cfg` files:
   ```bash
   sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
   ```
   Reports `Total Warnings: 0` and `Total Errors: 0` if valid.
2. **Statistics (`nagiostats`):**
   Prints active host/service counts, check execution times, and latency.
3. **Running Plugins Directly:**
   Every plugin can be tested standalone from the shell before adding it to Nagios:
   ```bash
   /usr/local/nagios/libexec/check_http -H localhost -p 80
   echo $?
   ```
4. **External Command Pipe (`nagios.cmd`):**
   Nagios reads runtime commands (schedule check, add comment, disable notifications) from `/usr/local/nagios/var/rw/nagios.cmd` — this is how the CGI web UI sends commands to the Nagios daemon.

---

## Important Exam Points

- `nagios.cfg` is the master config file; `resource.cfg` defines `$USER1$` pointing to the plugins folder (`libexec/`).
- Always validate configuration changes using `nagios -v /path/to/nagios.cfg` before restarting the `nagios` service.
- `!` is the argument separator in `check_command` (e.g., `check_http_port!80!/health` sets `$ARG1$=80` and `$ARG2$=/health`).
