# Puppet Basics – Command Reference

> **Note:** On Ubuntu and CentOS/RHEL, Puppet binaries are installed in `/opt/puppetlabs/bin/`. Make sure it is in your `PATH` or prefix commands with `/opt/puppetlabs/bin/`.
> All sample outputs shown below are **illustrative**.

---

## 1. Check Puppet Version

- **Syntax:** `puppet --version`
- **What it does:** Displays the installed Puppet Agent/CLI version.
- **Example:**
```bash
puppet --version
```
- **Expected Output (Illustrative):**
```text
8.4.0
```

---

## 2. Validate Manifest Syntax

- **Syntax:** `puppet parser validate <manifest.pp>`
- **What it does:** Checks a `.pp` file for syntax errors without applying any changes.
- **Example:**
```bash
puppet parser validate site.pp
```
- **Expected Output (Illustrative):**
```text
(No output on success; exit code 0. Syntax errors print line number and message.)
```

---

## 3. Apply a Local Manifest (Masterless)

- **Syntax:** `sudo puppet apply [options] <manifest.pp>`
- **What it does:** Compiles and applies a local manifest directly on the current machine without needing a Puppet Master.
- **Example:**
```bash
sudo puppet apply hello.pp
```
- **Expected Output (Illustrative):**
```text
Notice: Compiled catalog for ubuntu-vm.local in environment production in 0.14 seconds
Notice: /Stage[main]/Main/File[/tmp/hello.txt]/ensure: defined content as '{sha256}...'
Notice: Applied catalog in 0.03 seconds
```

---

## 4. Dry-Run a Manifest (`--noop`)

- **Syntax:** `sudo puppet apply --noop <manifest.pp>`
- **What it does:** Simulates applying the manifest ("no-operation" mode) and shows what *would* change without modifying the system.
- **Example:**
```bash
sudo puppet apply --noop hello.pp
```
- **Expected Output (Illustrative):**
```text
Notice: Compiled catalog for ubuntu-vm.local in environment production in 0.12 seconds
Notice: /Stage[main]/Main/File[/tmp/hello.txt]/ensure: current_value 'absent', should be 'file' (noop)
Notice: Class[Main]: Would have triggered 'refresh' from 1 event
Notice: Applied catalog in 0.02 seconds
```

---

## 5. Inspect Live System Resources (`puppet resource`)

- **Syntax:** `puppet resource <resource_type> [resource_title]`
- **What it does:** Queries the current OS state and prints it in Puppet DSL format. Great for learning resource attributes.
- **Example:**
```bash
puppet resource user root
puppet resource service ssh
```
- **Expected Output (Illustrative):**
```puppet
user { 'root':
  ensure             => 'present',
  gid                => 0,
  home               => '/root',
  shell              => '/bin/bash',
  uid                => 0,
}
```

---

## 6. View Resource Documentation (`puppet describe`)

- **Syntax:** `puppet describe <resource_type>` (or `puppet describe --list`)
- **What it does:** Prints built-in documentation and valid attributes for any Puppet resource type.
- **Example:**
```bash
puppet describe file -s
```
- **Expected Output (Illustrative):**
```text
file
====
Manages files, including their content, ownership, and permissions.

Parameters: backup, checksum, content, ensure, force, group, mode, owner, path, source...
```

---

## 7. Query System Facts (`facter`)

- **Syntax:** `facter [fact_name]`
- **What it does:** Displays hardware, OS, and networking facts collected from the current machine.
- **Example:**
```bash
facter os.name os.release.major networking.ip
```
- **Expected Output (Illustrative):**
```text
{
  networking => {
    ip => "192.168.56.10"
  },
  os => {
    name => "Ubuntu",
    release => {
      major => "22.04"
    }
  }
}
```

---

## 8. Run Puppet Agent Manually

- **Syntax:** `sudo puppet agent -t` (same as `--test`: runs once in foreground with verbose output)
- **What it does:** Connects to the Puppet Master, sends facts, downloads the catalog, and applies it immediately.
- **Example:**
```bash
sudo puppet agent -t
```
- **Expected Output (Illustrative):**
```text
Info: Using environment 'production'
Info: Retrieving pluginfacts
Info: Retrieving plugin
Info: Caching catalog for client01.example.local
Info: Applying configuration version '1700000123'
Notice: Applied catalog in 0.45 seconds
```

---

## 9. Check and Sign Certificates on Puppet Master

> **Version Note:** Puppet 6/7/8 use `puppetserver ca`. Legacy Puppet 5 used `puppet cert list` and `puppet cert sign` (removed in Puppet 6+).

- **Syntax:**
  - `sudo puppetserver ca list`
  - `sudo puppetserver ca sign --certname <client_fqdn>`
- **What it does:** Lists pending/signed agent certificates and signs a client CSR on the Master.
- **Example:**
```bash
sudo puppetserver ca list
sudo puppetserver ca sign --certname client01.example.local
```
- **Expected Output (Illustrative):**
```text
Requested Certificates:
    client01.example.local    (SHA256)  AB:CD:12:34:...
Successfully signed certificate request for client01.example.local
```

---

## 10. Print Active Puppet Configuration

- **Syntax:** `puppet config print [setting_name]`
- **What it does:** Shows active configuration values from `puppet.conf` and defaults.
- **Example:**
```bash
puppet config print server certname runinterval
```
- **Expected Output (Illustrative):**
```text
server = puppetmaster.example.local
certname = client01.example.local
runinterval = 1800
```
