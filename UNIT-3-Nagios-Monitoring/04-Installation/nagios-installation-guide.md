# Nagios Core Installation Guide (Package Manager & Source Compilation)

Nagios Core can be installed either using Linux package managers (`apt-get`/`dpkg` on Ubuntu, `yum`/`rpm` on CentOS/RHEL) or by compiling from source (the standard university lab approach for Nagios Core 4.x).

---

## 1. Prerequisites

- Ubuntu 20.04 / 22.04 / 24.04 LTS or CentOS / RHEL / Rocky Linux 8 or 9
- `sudo` / root access
- Open TCP port **80** (Apache Web UI) and **5666** (if using NRPE)

---

## 2. Method A: Installation via Package Manager

### On Ubuntu (`apt-get` / `dpkg`)
```bash
sudo apt-get update
sudo apt-get install -y nagios4 nagios-plugins-contrib nagios-nrpe-plugin apache2

# Enable required Apache modules
sudo a2enmod authz_groupfile auth_digest cgi
sudo systemctl restart apache2 nagios4

# Set web UI password (Ubuntu nagios4 uses /etc/nagios4/htdigest.users or htpasswd)
sudo htdigest -c /etc/nagios4/htdigest.users "Nagios4" nagiosadmin

# Verify installed packages with dpkg
dpkg -l | grep -E "nagios|monitoring-plugins"
```

### On CentOS / RHEL (`yum` / `rpm`)
Nagios packages are hosted in the **EPEL** repository:
```bash
sudo yum install -y epel-release
sudo yum install -y nagios nagios-plugins-all httpd

# Set web UI password
sudo htpasswd -c /etc/nagios/passwd nagiosadmin

# Start and enable services
sudo systemctl enable --now httpd nagios

# Verify installed packages with rpm
rpm -qa | grep nagios
```

---

## 3. Method B: Compiling and Installing Nagios Core from Source (Recommended for Labs)

Compiling from source places everything cleanly in `/usr/local/nagios/` regardless of distribution.

### Step 1: Install Build Prerequisites
**Ubuntu:**
```bash
sudo apt-get update
sudo apt-get install -y autoconf gcc libc6 make wget unzip apache2 php \
  libapache2-mod-php libgd-dev openssl libssl-dev
```

**CentOS / RHEL:**
```bash
sudo yum install -y gcc glibc glibc-common make gettext automake autoconf \
  wget openssl-devel net-snmp net-snmp-utils gd gd-devel httpd php unzip
```

### Step 2: Create Nagios User and Command Group
```bash
sudo useradd nagios
sudo groupadd nagcmd
sudo usermod -a -G nagcmd nagios

# Ubuntu Apache user is www-data; CentOS/RHEL Apache user is apache:
sudo usermod -a -G nagcmd www-data   # Ubuntu
# sudo usermod -a -G nagcmd apache   # CentOS/RHEL
```

### Step 3: Download, Compile, and Install Nagios Core
```bash
cd /tmp
wget -O nagioscore.tar.gz https://github.com/NagiosEnterprises/nagioscore/releases/download/nagios-4.5.2/nagios-4.5.2.tar.gz
tar xzf nagioscore.tar.gz
cd nagios-4.5.2

# On Ubuntu:
./configure --with-httpd-conf=/etc/apache2/sites-enabled
# On CentOS/RHEL use: ./configure --with-httpd-conf=/etc/httpd/conf.d

make all
sudo make install-groups-users || true
sudo make install
sudo make install-init
sudo make install-daemoninit
sudo make install-commandmode
sudo make install-config
sudo make install-webconf
```

### Step 4: Compile and Install Nagios Plugins
```bash
cd /tmp
wget -O nagios-plugins.tar.gz https://github.com/nagios-plugins/nagios-plugins/releases/download/release-2.4.11/nagios-plugins-2.4.11.tar.gz
tar xzf nagios-plugins.tar.gz
cd nagios-plugins-2.4.11
./configure --with-nagios-user=nagios --with-nagios-group=nagios
make
sudo make install
```

### Step 5: Configure Apache Web Server & Auth
```bash
# Ubuntu:
sudo a2enmod rewrite cgi
sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
sudo systemctl restart apache2
sudo systemctl enable --now nagios

# CentOS/RHEL:
# sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
# sudo firewall-cmd --add-service=http --permanent && sudo firewall-cmd --reload
# sudo systemctl enable --now httpd nagios
```

---

## 4. Verification

```bash
# Pre-flight configuration check
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg

# Check service status
sudo systemctl status nagios --no-pager

# Test plugin execution
/usr/local/nagios/libexec/check_http -H localhost
```
Open `http://<SERVER_IP>/nagios` and sign in with `nagiosadmin`.

---

## 5. Troubleshooting

- **SELinux blocking CGI on CentOS/RHEL:** Check `getenforce`. In lab VMs, test with `sudo setenforce 0` or configure proper `httpd_sys_script_exec_t` contexts.
- **`You don't have permission to access /nagios`:** Verify `/usr/local/nagios/etc/htpasswd.users` exists and has `Require valid-user` in Apache `nagios.conf`.
- **Firewall blocking port 80:**
  - Ubuntu: `sudo ufw allow 80/tcp`
  - CentOS/RHEL: `sudo firewall-cmd --add-service=http --permanent && sudo firewall-cmd --reload`
