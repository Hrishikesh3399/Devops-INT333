# Practical 2: Install and Configure Puppet on a Virtual Machine

## Aim

To install Puppet Agent on an Ubuntu Linux (and/or CentOS/RHEL) virtual machine and perform basic Puppet configuration.

---

## Requirements

- Running Ubuntu 22.04 LTS VM (or CentOS/RHEL 8/9 VM) with `sudo` privileges
- Internet access inside the VM
- At least 1 GB RAM (2–4 GB if installing Puppet Server)

---

## Theory

Puppet packages are not always up to date in default OS repositories, so Puppet Inc. provides official apt/yum release packages (`puppet8-release` or `puppet7-release`). Once installed, Puppet places its executables under `/opt/puppetlabs/bin/` and its main config file at `/etc/puppetlabs/puppet/puppet.conf`.

Even in standalone mode (`puppet apply`), configuring `puppet.conf`, `certname`, and `PATH` ensures all Puppet tools (`puppet`, `facter`) run smoothly.

---

## Procedure

### Step 1: Update System Packages
Update the package index and install `wget` or `curl`.

### Step 2: Add the Puppet Repository and Install `puppet-agent`
Follow the steps for Ubuntu (or CentOS/RHEL).

### Step 3: Add Puppet Binaries to `PATH`
Link or export `/opt/puppetlabs/bin` so `puppet` and `facter` can be called directly.

### Step 4: Configure `/etc/puppetlabs/puppet/puppet.conf`
Set `certname` and basic `[main]` / `[agent]` settings.

### Step 5: Verify Installation and Facter
Run `puppet --version`, `facter os`, and `puppet config print`.

---

## Commands and Configuration

### On Ubuntu 22.04 (Jammy)

```bash
# 1. Update apt and download Puppet 8 release package
sudo apt update
wget https://apt.puppet.com/puppet8-release-jammy.deb
sudo dpkg -i puppet8-release-jammy.deb
sudo apt update

# 2. Install puppet-agent
sudo apt install -y puppet-agent

# 3. Export PATH for current session and persist in ~/.bashrc
export PATH=/opt/puppetlabs/bin:$PATH
echo 'export PATH=/opt/puppetlabs/bin:$PATH' >> ~/.bashrc
```

### On CentOS / RHEL 8 or 9 (Alternative)

```bash
# Replace el8 with el9 for RHEL/Rocky/AlmaLinux 9
sudo rpm -Uvh https://yum.puppet.com/puppet8-release-el-8.noarch.rpm
sudo dnf install -y puppet-agent
export PATH=/opt/puppetlabs/bin:$PATH
```

### Basic `/etc/puppetlabs/puppet/puppet.conf` Configuration

```ini
[main]
certname = node01.lab.local
server = puppetmaster.lab.local
environment = production
runinterval = 30m
```

Add hostname mapping in `/etc/hosts` for local lab resolution (replace with your VM IP):

```text
127.0.0.1 localhost
<VM_IP> node01.lab.local node01
```

### Verification Commands

```bash
puppet --version
facter os.name os.release.full
puppet config print certname environment
```

---

## Expected Output

*(Illustrative output)*

```text
$ puppet --version
8.4.0

$ facter os.name os.release.full
{
  os => {
    name => "Ubuntu",
    release => {
      full => "22.04"
    }
  }
}

$ puppet config print certname environment
certname = node01.lab.local
environment = production
```

---

## Result

Puppet Agent was successfully installed on the Linux virtual machine, `PATH` and `puppet.conf` were configured, and Facter and Puppet CLI commands were verified.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `puppet: command not found` | `/opt/puppetlabs/bin` not in `PATH` | Run `export PATH=/opt/puppetlabs/bin:$PATH` or use `/opt/puppetlabs/bin/puppet`. |
| `sudo: puppet: command not found` | `sudo` resets `PATH` (`secure_path`) | Use `sudo /opt/puppetlabs/bin/puppet ...` or `sudo env "PATH=$PATH" puppet ...`. |
| `dpkg: error processing archive` | Wrong Ubuntu codename `.deb` downloaded | Match codename (`focal` for 20.04, `jammy` for 22.04, `noble` for 24.04). |
