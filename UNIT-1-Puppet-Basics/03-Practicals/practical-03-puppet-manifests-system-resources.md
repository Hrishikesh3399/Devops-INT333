# Practical 3: Create and Apply Puppet Manifests to Manage System Resources

## Aim

To write, validate, dry-run, and apply Puppet manifests (`.pp`) to declaratively manage system resources including packages, files, directories, users, and services.

---

## Requirements

- Linux VM (Ubuntu 22.04 or CentOS/RHEL) with `puppet-agent` installed
- `sudo` privileges
- Text editor (`nano` or `vim`)

---

## Theory

Puppet models every manageable part of an operating system as a **resource** (such as `package`, `file`, `user`, `group`, `service`, and `exec`). Each resource has a **type**, a **title**, and **attributes**.

By using `puppet parser validate` and `puppet apply --noop`, you can catch syntax errors and preview system changes before applying them. Applying a manifest twice demonstrates **idempotency**: the first run makes the changes, and the second run makes zero changes.

---

## Procedure

### Step 1: Create a Working Directory for Manifests
Create `~/puppet-labs/` to store your `.pp` files.

### Step 2: Write a Manifest (`system_setup.pp`)
Define resources to:
1. Create a user `labuser`.
2. Create a directory `/opt/devops-demo`.
3. Create a welcome file inside `/opt/devops-demo/info.txt`.
4. Install the `tree` and `nginx` packages.
5. Ensure the `nginx` service is running and enabled at boot.

### Step 3: Validate and Dry-Run
Run `puppet parser validate` and `sudo /opt/puppetlabs/bin/puppet apply --noop`.

### Step 4: Apply the Manifest and Test Idempotency
Apply the manifest once, verify the resources on the OS, then run `puppet apply` a second time to confirm no duplicate changes occur.

---

## Commands and Configuration

Create `~/puppet-labs/system_setup.pp`:

```puppet
# ~/puppet-labs/system_setup.pp

# 1. Manage a system user
user { 'labuser':
  ensure     => present,
  managehome => true,
  shell      => '/bin/bash',
  comment    => 'INT333 DevOps Lab User',
}

# 2. Manage a directory
file { '/opt/devops-demo':
  ensure => directory,
  owner  => 'labuser',
  group  => 'labuser',
  mode   => '0755',
  require => User['labuser'],
}

# 3. Manage a file inside the directory
file { '/opt/devops-demo/info.txt':
  ensure  => file,
  content => "Managed by Puppet on ${facts['networking']['hostname']}\n",
  owner   => 'labuser',
  mode    => '0644',
  require => File['/opt/devops-demo'],
}

# 4. Install packages
package { ['tree', 'nginx']:
  ensure => installed,
}

# 5. Ensure nginx service is running and enabled
service { 'nginx':
  ensure  => running,
  enable  => true,
  require => Package['nginx'],
}
```

Run validation, dry-run, and apply:

```bash
cd ~/puppet-labs

# Validate syntax
/opt/puppetlabs/bin/puppet parser validate system_setup.pp

# Dry-run (--noop)
sudo /opt/puppetlabs/bin/puppet apply --noop system_setup.pp

# Apply manifest (1st run)
sudo /opt/puppetlabs/bin/puppet apply system_setup.pp

# Apply manifest again (2nd run - idempotency check)
sudo /opt/puppetlabs/bin/puppet apply system_setup.pp
```

Verify resources on the OS:

```bash
id labuser
cat /opt/devops-demo/info.txt
systemctl status nginx --no-pager
```

---

## Expected Output

*(Illustrative output)*

```text
# 1st run:
Notice: Compiled catalog for node01.lab.local in environment production in 0.18 seconds
Notice: /Stage[main]/Main/User[labuser]/ensure: created
Notice: /Stage[main]/Main/File[/opt/devops-demo]/ensure: created
Notice: /Stage[main]/Main/File[/opt/devops-demo/info.txt]/ensure: defined content as '{sha256}...'
Notice: /Stage[main]/Main/Package[tree]/ensure: created
Notice: /Stage[main]/Main/Package[nginx]/ensure: created
Notice: /Stage[main]/Main/Service[nginx]/ensure: ensure changed 'stopped' to 'running'
Notice: Applied catalog in 4.21 seconds

# 2nd run (idempotent - no resource changes):
Notice: Compiled catalog for node01.lab.local in environment production in 0.15 seconds
Notice: Applied catalog in 0.19 seconds
```

---

## Result

Puppet manifests were successfully written, validated, dry-run tested, and applied to manage users, files, packages, and services idempotently on the VM.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `Could not parse for environment production: Syntax error` | Missing comma `,` or wrong quote/brace in `.pp` file | Run `puppet parser validate` and check the reported line number. |
| `Execution of '/usr/bin/apt-get ...' returned 100` | Stale apt cache or no internet | Run `sudo apt update` before applying package resources. |
| `Permission denied` when creating `/opt/...` | Forgot `sudo` | Run `puppet apply` with `sudo /opt/puppetlabs/bin/puppet apply ...`. |
| `Failed to find dependency Package[nginx]` | Typo in resource capitalization in `require` | Resource references in `require` must capitalize the type: `Package['nginx']`. |
