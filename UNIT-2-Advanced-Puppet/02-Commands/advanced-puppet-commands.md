# Advanced Puppet – Command Reference

> **Note:** All sample outputs shown below are **illustrative**. Prefix commands with `/opt/puppetlabs/bin/` or `/opt/puppetlabs/server/bin/` if not in `PATH`.

---

## 1. Install a Module from Puppet Forge

- **Syntax:** `sudo puppet module install <author-modulename> [--version <ver>]`
- **What it does:** Downloads and installs a community or official module (along with dependencies) into the environment's `modules/` folder.
- **Example:**
```bash
sudo /opt/puppetlabs/bin/puppet module install puppetlabs-apache
```
- **Expected Output (Illustrative):**
```text
Notice: Preparing to install into /etc/puppetlabs/code/environments/production/modules ...
Notice: Downloading from https://forgeapi.puppet.com ...
Notice: Installing -- do not interrupt ...
/etc/puppetlabs/code/environments/production/modules
└─┬ puppetlabs-apache (v12.0.0)
  ├── puppetlabs-stdlib (v9.4.1)
  └── puppetlabs-concat (v9.0.1)
```

---

## 2. List Installed Modules

- **Syntax:** `puppet module list [--tree]`
- **What it does:** Displays installed Puppet modules and their versions.
- **Example:**
```bash
/opt/puppetlabs/bin/puppet module list
```
- **Expected Output (Illustrative):**
```text
/etc/puppetlabs/code/environments/production/modules
├── mymodule (v0.1.0)
└── puppetlabs-stdlib (v9.4.1)
```

---

## 3. Apply a Module Locally with Custom Modulepath

- **Syntax:** `sudo puppet apply --modulepath=<path> -e "include <classname>"`
- **What it does:** Executes a class from a local module directory without needing a Puppet Master.
- **Example:**
```bash
sudo /opt/puppetlabs/bin/puppet apply --modulepath=~/puppet-modules -e "include webserver"
```
- **Expected Output (Illustrative):**
```text
Notice: Compiled catalog for node01.lab.local in environment production in 0.25 seconds
Notice: /Stage[main]/Webserver/Package[nginx]/ensure: created
Notice: /Stage[main]/Webserver/Service[nginx]/ensure: ensure changed 'stopped' to 'running'
Notice: Applied catalog in 3.12 seconds
```

---

## 4. Manage Certificates on Puppet Server (`puppetserver ca`)

> **Version Note:** `puppetserver ca` is used in Puppet 6/7/8. Legacy Puppet 5 used `puppet cert`.

- **Syntax:**
  - `sudo puppetserver ca list [--all]`
  - `sudo puppetserver ca sign --certname <fqdn>`
  - `sudo puppetserver ca clean --certname <fqdn>`
- **What it does:** Views pending/signed certificates, signs an agent CSR, or revokes and removes an old certificate.
- **Example:**
```bash
sudo /opt/puppetlabs/bin/puppetserver ca list --all
sudo /opt/puppetlabs/bin/puppetserver ca clean --certname agent01.lab.local
```
- **Expected Output (Illustrative):**
```text
Signed Certificates:
    puppetmaster.lab.local   (SHA256)  11:22:33:...  alt names: ["DNS:puppet", "DNS:puppetmaster.lab.local"]
    agent01.lab.local        (SHA256)  44:55:66:...
```

---

## 5. Regenerate Agent SSL Certificate (Client Side)

- **Syntax:** `sudo puppet ssl clean` (Puppet 7/8)
- **What it does:** Deletes cached client certificates and private keys so the agent can request a fresh certificate from the Master. *(In Puppet 5/6, remove `/etc/puppetlabs/puppet/ssl` manually.)*
- **Example:**
```bash
sudo /opt/puppetlabs/bin/puppet ssl clean
```
- **Expected Output (Illustrative):**
```text
Notice: Removed /etc/puppetlabs/puppet/ssl/certs/agent01.lab.local.pem
Notice: Removed /etc/puppetlabs/puppet/ssl/private_keys/agent01.lab.local.pem
```

---

## 6. Test Agent Against Master in Dry-Run Mode

- **Syntax:** `sudo puppet agent --test --noop`
- **What it does:** Connects to the Master, pulls the compiled catalog, and previews changes without modifying the client.
- **Example:**
```bash
sudo /opt/puppetlabs/bin/puppet agent --test --noop
```
- **Expected Output (Illustrative):**
```text
Info: Using environment 'production'
Notice: /Stage[main]/Webserver/File[/var/www/html/index.html]/content: current_value '{sha256}aaa...', should be '{sha256}bbb...' (noop)
Notice: Applied catalog in 0.34 seconds
```

---

## 7. Lookup Hiera Data

- **Syntax:** `puppet lookup <key> [--node <certname>] [--explain]`
- **What it does:** Queries Hiera to see what value a key resolves to for a given node (`--explain` shows the hierarchy search path).
- **Example:**
```bash
/opt/puppetlabs/bin/puppet lookup webserver::port --explain
```
- **Expected Output (Illustrative):**
```text
Searching for "webserver::port"
  Found key: "webserver::port" value: 8080
```

---

## 8. Manage Puppet Server and Agent System Services

- **Syntax:**
  - `sudo systemctl status puppetserver`
  - `sudo systemctl restart puppetserver`
  - `sudo systemctl status puppet`
- **What it does:** Checks status or restarts the Puppet Server (Master) and Puppet Agent services on Ubuntu and CentOS/RHEL.
- **Example:**
```bash
sudo systemctl status puppetserver --no-pager
```
- **Expected Output (Illustrative):**
```text
● puppetserver.service - puppetserver Service
     Loaded: loaded (/lib/systemd/system/puppetserver.service; enabled)
     Active: active (running) since Sun 2026-08-10 10:15:02 UTC; 5min ago
```
