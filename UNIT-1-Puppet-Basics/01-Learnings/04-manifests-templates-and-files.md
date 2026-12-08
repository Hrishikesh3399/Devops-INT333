# Manifests, Templates, Files, and Isolated Development

## 1. Puppet Manifests (`.pp`)

A **manifest** is a Puppet program written in Puppet DSL and saved with the `.pp` extension. The main entry-point manifest on a Puppet Master is typically `site.pp` inside `/etc/puppetlabs/code/environments/production/manifests/`.

Manifests are made up of **resources** following this syntax:

```puppet
resource_type { 'resource_title':
  attribute1 => value1,
  attribute2 => value2,
}
```

### Common Resource Types
```puppet
package { 'nginx':
  ensure => installed,
}

service { 'nginx':
  ensure  => running,
  enable  => true,
  require => Package['nginx'],
}

file { '/var/www/html/index.html':
  ensure  => file,
  content => "<h1>Managed by Puppet</h1>\n",
  mode    => '0644',
}
```

---

## 2. Templates (`.epp` and `.erb`)

When configuration files need dynamic values (like the server's hostname, IP address, or port), static files are not enough. Puppet uses **templates**.

- **EPP (Embedded Puppet) – `.epp`:** Modern Puppet-native template syntax (recommended in Puppet 5+).
- **ERB (Embedded Ruby) – `.erb`:** Older Ruby-based template syntax still common in legacy modules.

### EPP Template Example (`motd.epp`)
```epp
<%- | String $env_name | -%>
Welcome to <%= $facts['networking']['hostname'] %>
OS: <%= $facts['os']['name'] %> <%= $facts['os']['release']['full'] %>
Environment: <%= $env_name %>
```

### Applying an EPP Template in a Manifest
```puppet
file { '/etc/motd':
  ensure  => file,
  content => epp('mymodule/motd.epp', { 'env_name' => 'lab' }),
}
```

---

## 3. Static Files

When a file does not need variable substitution (for example, an SSL chain, script, or fixed config), store it in a module's `files/` directory and reference it via `source`:

```puppet
file { '/etc/myapp/app.conf':
  ensure => file,
  source => 'puppet:///modules/mymodule/app.conf',
  owner  => 'root',
  group  => 'root',
  mode   => '0644',
}
```
Here, `puppet:///modules/mymodule/app.conf` automatically maps to `<modulepath>/mymodule/files/app.conf`.

---

## 4. Puppet Development in Isolation

Developing Puppet code directly on production servers is risky. **Developing in isolation** means testing manifests and modules locally on disposable virtual machines before pushing to a live Puppet Master.

### Common Isolation Approaches
1. **VirtualBox + Learning VMs:** Import pre-configured Ubuntu/CentOS VMs, take a VM snapshot, and test manifests safely.
2. **Vagrant + VirtualBox:** Spin up clean VMs using a `Vagrantfile`, run `puppet apply`, and run `vagrant destroy` when done.
3. **Dry-Run (`--noop`) & Parser Validation:**
   - `puppet parser validate init.pp` checks syntax without changing anything.
   - `puppet apply --noop init.pp` simulates changes safely.
4. **Puppet Development Kit (PDK):** Provides `pdk validate` and `pdk test unit` for local linting and RSpec unit tests.

---

## Important Exam Points

- **Manifests** use `.pp`; **Templates** use `.epp` (Embedded Puppet) or `.erb` (Embedded Ruby).
- Use `content =>` for inline strings or templates, and `source => 'puppet:///modules/...'` for static files.
- Developing in isolation using **VirtualBox snapshots**, **Vagrant**, and `--noop` prevents breaking live infrastructure.
