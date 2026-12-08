# Puppet Modules, Classes, and Functions

## 1. Puppet Modules

A **module** is a self-contained, reusable directory bundle containing manifests, templates, files, and metadata for managing a specific service (like `nginx`, `mysql`, or `ntp`).

### Standard Module Directory Layout
```text
nginx/
├── manifests/
│   ├── init.pp        # Entry class: class nginx { ... }
│   ├── install.pp     # Subclass: class nginx::install { ... }
│   ├── config.pp      # Subclass: class nginx::config { ... }
│   └── service.pp     # Subclass: class nginx::service { ... }
├── templates/
│   └── nginx.conf.epp # EPP/ERB templates
├── files/
│   └── index.html     # Static files
├── facts.d/           # External facts
├── lib/               # Custom functions, types, facts (Ruby)
└── metadata.json      # Module version and dependencies
```

Modules are placed in `/etc/puppetlabs/code/environments/production/modules/` (or a custom `--modulepath` during `puppet apply`).

---

## 2. Puppet Classes

A **class** is a named block of Puppet code that groups related resources (e.g., all packages, configs, and services for a web server). Classes are **singletons**—each class can be evaluated only once per node.

### Parameterized Class Example (`manifests/init.pp`)
```puppet
class webserver (
  String $package_name = 'nginx',
  Integer $port        = 80,
) {
  package { $package_name:
    ensure => installed,
  }

  file { '/etc/nginx/conf.d/site.conf':
    ensure  => file,
    content => epp('webserver/site.conf.epp', { 'port' => $port }),
    require => Package[$package_name],
    notify  => Service[$package_name],
  }

  service { $package_name:
    ensure => running,
    enable => true,
  }
}
```

### Declaring Classes
1. **`include` style** (safe to call multiple times, pulls parameters from Hiera):
   ```puppet
   include webserver
   ```
2. **Resource-like style** (passes explicit parameters, can only be declared once):
   ```puppet
   class { 'webserver':
     port => 8080,
   }
   ```

---

## 3. Puppet Built-in Functions

Functions run on the **Puppet Server during catalog compilation** (or locally during `puppet apply`) to transform data, log messages, or load templates.

Common built-in functions:
- `epp('module/file.epp', { ... })` / `template('module/file.erb')`: Render templates.
- `lookup('key')`: Fetch data from Hiera.
- `notice("...")`, `warning("...")`, `fail("...")`: Logging and aborting compilation.
- `defined(Package['nginx'])`: Check if a resource/class is already declared.

---

## 4. Custom Functions

When built-in functions are not enough, you can write **custom functions** inside a module:

### Option A: Puppet Language Function (`functions/greet.pp`)
```puppet
# modules/mymodule/functions/greet.pp
function mymodule::greet(String $user) >> String {
  "Hello ${user}, configured by Puppet!"
}
```
Called in a manifest: `$msg = mymodule::greet('devops')`

### Option B: Modern Ruby Function API (`lib/puppet/functions/mymodule/port_check.rb`)
```ruby
Puppet::Functions.create_function(:'mymodule::is_privileged_port') do
  dispatch :check_port do
    param 'Integer', :port
  end

  def check_port(port)
    port < 1024
  end
end
```

---

## Important Exam Points

1. Every module's entry manifest `manifests/init.pp` **must** define a class with the exact same name as the module.
2. `include` allows multiple declarations (idempotent class inclusion), whereas `class { 'name': }` throws a duplicate declaration error if declared twice.
3. Puppet functions execute during **catalog compilation** on the Master, not on the Agent.
