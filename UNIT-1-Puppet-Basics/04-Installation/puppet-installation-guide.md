# Puppet Installation Guide (Ubuntu & CentOS/RHEL)

This guide covers installing **Puppet Agent** (for standalone manifests or client nodes) and **Puppet Server** (for Master nodes).

---

## 1. Prerequisites

- **OS:** Ubuntu 20.04 / 22.04 / 24.04 LTS, or CentOS / RHEL / Rocky Linux 8 or 9
- **RAM:**
  - Puppet Agent only: 512 MB – 1 GB
  - Puppet Server (Master): 2 GB minimum (4 GB recommended)
- **Network & Ports:**
  - TCP **8140** open from Agents to Puppet Master
  - Working DNS or `/etc/hosts` entries between Master and Agents
- **Time Sync:** NTP / `chrony` enabled (SSL certificates fail if clocks are out of sync)

---

## 2. Installation on Ubuntu (22.04 LTS)

### Step A: Add Official Puppet 8 Repository
```bash
sudo apt update
sudo apt install -y wget ca-certificates
wget https://apt.puppet.com/puppet8-release-jammy.deb
sudo dpkg -i puppet8-release-jammy.deb
sudo apt update
```
*(For Ubuntu 20.04 use `focal`, for Ubuntu 24.04 use `noble`. For Puppet 7 replace `puppet8` with `puppet7`.)*

### Step B: Install Puppet Agent (on Clients or Standalone VMs)
```bash
sudo apt install -y puppet-agent
```

### Step C: Install Puppet Server (Only on Puppet Master VM)
```bash
sudo apt install -y puppetserver
```

---

## 3. Installation on CentOS / RHEL 8 & 9

### Step A: Add Official Puppet 8 Repository
```bash
# For RHEL/CentOS/Rocky 8:
sudo rpm -Uvh https://yum.puppet.com/puppet8-release-el-8.noarch.rpm

# For RHEL/CentOS/Rocky 9:
# sudo rpm -Uvh https://yum.puppet.com/puppet8-release-el-9.noarch.rpm
```

### Step B: Install Puppet Agent or Server
```bash
# Agent (on Clients or Standalone VMs):
sudo dnf install -y puppet-agent

# Server (Only on Master VM):
sudo dnf install -y puppetserver
```

---

## 4. Post-Install Configuration

### Add Puppet to PATH
```bash
echo 'export PATH=/opt/puppetlabs/bin:/opt/puppetlabs/server/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Adjust Puppet Server Memory (Important for 2 GB Lab VMs)
By default, `puppetserver` reserves 2 GB JVM heap (`-Xms2g -Xmx2g`), which can crash low-RAM VMs. Edit `/etc/default/puppetserver` (Ubuntu) or `/etc/sysconfig/puppetserver` (CentOS/RHEL):

```ini
JAVA_ARGS="-Xms512m -Xmx512m -Djruby.logger.class=com.puppetlabs.jruby_utils.jruby.Slf4jLogger"
```

### Configure `/etc/puppetlabs/puppet/puppet.conf`
On **Master**:
```ini
[server]
vardir = /opt/puppetlabs/server/data/puppetserver
logdir = /var/log/puppetlabs/puppetserver
rundir = /var/run/puppetlabs/puppetserver
pidfile = /var/run/puppetlabs/puppetserver/puppetserver.pid
codedir = /etc/puppetlabs/code

[main]
certname = puppetmaster.lab.local
server = puppetmaster.lab.local
```

On **Agent**:
```ini
[main]
certname = agent01.lab.local
server = puppetmaster.lab.local
```

### Start Services
```bash
# On Master:
sudo systemctl enable --now puppetserver

# On Agent (optional daemon mode):
sudo systemctl enable --now puppet
```

---

## 5. Verification

```bash
puppet --version
facter --version
sudo systemctl status puppetserver --no-pager   # On Master
```

---

## 6. Troubleshooting

- **Puppet Server fails to start / OOM killed:** Reduce `JAVA_ARGS` in `/etc/default/puppetserver` (or `/etc/sysconfig/puppetserver`) to `-Xms512m -Xmx512m`.
- **Certificate time validation error:** Sync system clocks with `sudo timedatectl set-ntp true`.
- **Connection refused on port 8140:** Allow port 8140 on the Master firewall:
  - Ubuntu (`ufw`): `sudo ufw allow 8140/tcp`
  - CentOS/RHEL (`firewalld`): `sudo firewall-cmd --add-port=8140/tcp --permanent && sudo firewall-cmd --reload`
