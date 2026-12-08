# Practical 1: Install and Configure Nagios Core on Ubuntu / CentOS

## Aim

To install and configure Nagios Core, Nagios Plugins, and the Apache CGI web interface on an Ubuntu Linux (or CentOS/RHEL) virtual machine, and verify the local host checks.

---

## Requirements

- Linux VM: Ubuntu 22.04 LTS (or CentOS/RHEL 8/9)
- `sudo` privileges and active internet connection
- TCP port **80** open for the Nagios web UI

---

## Theory

Nagios Core is the monitoring scheduler, while Nagios Plugins (`nagios-plugins`) provide the executable checks (`check_ping`, `check_http`, `check_disk`, `check_load`, `check_ssh`). Apache serves Nagios's compiled CGI binaries over HTTP with Basic Authentication (`htpasswd.users`).

For full step-by-step installation via both package managers (`apt-get`/`dpkg` and `yum`/`rpm`) and compiling from source, see [Nagios Installation Guide](../04-Installation/nagios-installation-guide.md).

---

## Procedure

### Step 1: Install Prerequisites and Compile/Install Nagios Core + Plugins
Install Apache, GCC, PHP, GD libraries, compile Nagios Core from source (or install `nagios4` via `apt`), and install Nagios Plugins.

### Step 2: Create the `nagiosadmin` Web Interface User
Set an HTTP Basic Auth password using `htpasswd`.

### Step 3: Verify `nagios.cfg` Syntax
Run `nagios -v` to confirm zero warnings and zero errors.

### Step 4: Start Apache and Nagios Services
Enable and start `apache2` (or `httpd`) and `nagios`.

### Step 5: Access the Nagios Web Interface
Open `http://<NAGIOS_VM_IP>/nagios` in a browser and log in as `nagiosadmin`.

---

## Commands and Configuration

Quick source-build summary on Ubuntu 22.04 (refer to [04-Installation/nagios-installation-guide.md](../04-Installation/nagios-installation-guide.md) for CentOS/RHEL and package-manager steps):

```bash
# 1. Install build dependencies
sudo apt update
sudo apt install -y autoconf gcc libc6 make wget unzip apache2 php \
  libapache2-mod-php7.4 libgd-dev openssl libssl-dev || \
sudo apt install -y autoconf gcc libc6 make wget unzip apache2 php \
  libapache2-mod-php libgd-dev openssl libssl-dev

# 2. Create nagios user and nagcmd group
sudo useradd nagios
sudo groupadd nagcmd
sudo usermod -a -G nagcmd nagios
sudo usermod -a -G nagcmd www-data

# 3. Download, configure, and compile Nagios Core (check latest 4.x version URL)
cd /tmp
wget -O nagioscore.tar.gz https://github.com/NagiosEnterprises/nagioscore/releases/download/nagios-4.5.2/nagios-4.5.2.tar.gz
tar xzf nagioscore.tar.gz
cd nagios-4.5.2
./configure --with-httpd-conf=/etc/apache2/sites-enabled
make all
sudo make install
sudo make install-init
sudo make install-daemoninit
sudo make install-commandmode
sudo make install-config
sudo make install-webconf

# 4. Enable Apache CGI & rewrite modules and create nagiosadmin login
sudo a2enmod rewrite cgi
sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin

# 5. Install Nagios Plugins from apt (or compile nagios-plugins from source)
sudo apt install -y monitoring-plugins
# Symlink or compile so /usr/local/nagios/libexec has standard plugins:
sudo ln -sf /usr/lib/nagios/plugins/* /usr/local/nagios/libexec/

# 6. Validate config and start services
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
sudo systemctl restart apache2
sudo systemctl enable --now nagios
```

Verify Nagios is running and responding locally:

```bash
sudo systemctl status nagios --no-pager
curl -u nagiosadmin:<YOUR_LAB_PASSWORD> -I http://localhost/nagios/
```

---

## Expected Output

*(Illustrative output)*

```text
$ sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
Total Warnings: 0
Total Errors:   0
Things look okay - No serious problems were detected during the pre-flight check

$ curl -u nagiosadmin:<YOUR_LAB_PASSWORD> -I http://localhost/nagios/
HTTP/1.1 200 OK
Server: Apache/2.4.52 (Ubuntu)
Content-Type: text/html
```

---

## Result

Nagios Core and Nagios Plugins were installed, configured with Apache Basic Authentication, validated with `nagios -v`, and verified via both CLI and the Nagios Web Interface.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `404 Not Found` at `/nagios` | Apache `nagios.conf` not enabled or Apache not restarted | Run `sudo systemctl restart apache2` and check `/etc/apache2/sites-enabled/nagios.conf`. |
| `Error: Could not open command file '/usr/local/nagios/var/rw/nagios.cmd'` | `www-data` not in `nagcmd` group | Run `sudo usermod -a -G nagcmd www-data` and restart `apache2` and `nagios`. |
| `Return code of 127 is out of bounds` in Web UI | Plugin missing in `/usr/local/nagios/libexec/` | Compile `nagios-plugins` or verify plugin path in `resource.cfg` (`$USER1$`). |
