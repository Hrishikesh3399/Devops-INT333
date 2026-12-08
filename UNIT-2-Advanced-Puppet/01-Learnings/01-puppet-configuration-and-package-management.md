# Puppet Configuration and Package Management

## 1. Puppet Configuration (`puppet.conf`)

Puppet reads its configuration from `/etc/puppetlabs/puppet/puppet.conf` (INI-style sections).

| Section | Used By | Purpose |
| :--- | :--- | :--- |
| `[main]` | Both Agent & Server | Global settings (`certname`, `server`, `environment`) |
| `[server]` | Puppet Server | Server paths, `codedir`, `vardir` (legacy name: `[master]`) |
| `[agent]` | Puppet Agent | `runinterval`, `report`, `noop` |

### Example `puppet.conf`
```ini
[main]
certname = web01.lab.local
server = puppetmaster.lab.local
environment = production

[agent]
runinterval = 30m
report = true
```

### Environments and `modulepath`
Puppet separates code into **environments** (default: `production`) under `/etc/puppetlabs/code/environments/production/`:
- `manifests/site.pp`: Main entry manifest assigning classes to nodes.
- `modules/`: Local and Forge modules.
- `environment.conf`: Per-environment `modulepath` or `manifest` overrides.

---

## 2. Managing Packages Across Linux Distributions

Puppet's `package` resource automatically picks the OS package manager (`apt` on Ubuntu/Debian, `dnf`/`yum` on CentOS/RHEL).

### Ensure Installed, Specific Version, or Absent
```puppet
# Install latest if missing
package { 'curl':
  ensure => installed,
}

# Pin a specific version
package { 'nginx':
  ensure => '1.18.0-6ubuntu14.4',
}

# Remove a package completely (including configs on Debian/Ubuntu)
package { 'telnet':
  ensure => purged,
}
```

### Handling Different Package Names Across OSes
For Apache, Ubuntu names the package `apache2`, while CentOS/RHEL names it `httpd`:

```puppet
$web_pkg = $facts['os']['family'] ? {
  'Debian' => 'apache2',
  'RedHat' => 'httpd',
  default  => 'apache2',
}

package { $web_pkg:
  ensure => installed,
}
```

---

## 3. Resource Ordering and Relationships

Puppet does **not** guarantee resources run in top-to-bottom file order unless you define relationships:

- `before` / `require`: Ordering only (A runs before B).
- `notify` / `subscribe`: Ordering **plus refresh** (if config file changes, restart the service).
- **Chaining arrows:** `->` (ordering) and `~>` (ordering + notify/refresh).

```puppet
package { 'nginx':
  ensure => installed,
}
-> file { '/etc/nginx/sites-available/default':
  ensure => file,
  source => 'puppet:///modules/web/default.conf',
}
~> service { 'nginx':
  ensure => running,
  enable => true,
}
```
Here, `nginx` is installed first, then the config file is updated, and if the file changed, `nginx` automatically restarts (`~>`).

---

## Important Exam Points

1. `[server]` replaces `[master]` in Puppet 7/8 `puppet.conf`.
2. `package` `ensure` values: `present`/`installed`, `absent`, `purged`, `latest`, or a specific version string.
3. Difference between `->` (`require`/`before`) and `~>` (`subscribe`/`notify`): `~>` triggers a service refresh/restart when the upstream resource changes.
