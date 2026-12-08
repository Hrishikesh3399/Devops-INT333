# Making Configurations Dynamic and Extending Puppet

## 1. Making Configuration Dynamic

Hardcoding IPs, package names, or ports into manifests makes Puppet code rigid. Puppet provides four main ways to make configurations dynamic:

### A. Facter Facts (`$facts`)
Automatically adapts manifests to each node's OS, IP, CPU count, or memory:
```puppet
$worker_processes = $facts['processors']['count']
$ip_addr          = $facts['networking']['ip']
```

### B. Conditional Statements (`if`, `case`, Selector `?`)
```puppet
case $facts['os']['family'] {
  'Debian': {
    $pkg = 'apache2'
    $svc = 'apache2'
  }
  'RedHat': {
    $pkg = 'httpd'
    $svc = 'httpd'
  }
  default: {
    fail("Unsupported OS family: ${facts['os']['family']}")
  }
}
```

### C. Templates (EPP / ERB)
Templates inject facts and class variables into config files (like `nginx.conf` or `httpd.conf`) at compile time.

### D. Hiera (Separating Data from Code)
**Hiera** is Puppet's built-in key-value lookup system (`hiera.yaml`). It stores environment-specific values (like database ports, NTP servers, or encrypted secrets) in YAML files separate from Puppet manifests.

Example Hiera data (`data/os/Ubuntu.yaml`):
```yaml
---
webserver::package_name: 'apache2'
webserver::port: 80
```

---

## 2. Extending Puppet

Beyond standard manifests and modules, Puppet can be extended in four ways:

1. **Custom Facts (Ruby or External Facts):**
   - **External facts** (plain `.txt`/`.yaml`/executable scripts in `/etc/puppetlabs/facter/facts.d/` or `module/facts.d/`):
     ```yaml
     # /etc/puppetlabs/facter/facts.d/app_role.yaml
     ---
     server_role: web_frontend
     ```
   - **Ruby custom facts** (`module/lib/facter/custom_fact.rb`):
     ```ruby
     Facter.add(:app_env) do
       setcode do
         File.exist?('/etc/is_prod') ? 'production' : 'staging'
       end
     end
     ```
2. **Custom Functions:** Written in Puppet language (`functions/`) or Ruby (`lib/puppet/functions/`) for reusable logic.
3. **Defined Resource Types (`define`):** Reusable resource patterns that can be instantiated multiple times on the same node (unlike classes, which are singletons), e.g., multiple Nginx virtual hosts.
4. **Custom Types & Providers (Ruby):** Added under `lib/puppet/type/` and `lib/puppet/provider/` when managing a completely new software/API not supported by core Puppet.

---

## 3. Managing Resources: `puppet apply` vs Agent–Master

- **`puppet apply`:** Ideal for testing manifests locally, learning labs, or masterless setups (`puppet apply --modulepath=./modules -e "include webserver"`).
- **Puppet Agent + Master:** Used when managing multiple nodes centrally via `site.pp` node blocks:
  ```puppet
  # /etc/puppetlabs/code/environments/production/manifests/site.pp
  node 'web01.lab.local' {
    include webserver
  }

  node default {
    include base_setup
  }
  ```

---

## Important Exam Points

- **Hiera** separates configuration **data** (YAML) from Puppet **code** (`.pp` manifests).
- **Classes** can only be instantiated once per node (singleton); **Defined Types (`define`)** can be instantiated multiple times with unique titles (e.g., creating multiple virtual hosts).
- **Facts** run on the **Agent**; **Functions** and **Templates** are evaluated on the **Master** during catalog compilation.
