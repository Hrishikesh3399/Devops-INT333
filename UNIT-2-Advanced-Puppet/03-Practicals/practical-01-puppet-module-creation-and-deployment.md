# Practical 1: Puppet Module Creation and Deployment

## Aim

To create a custom, reusable Puppet module with parameterized classes, static files, and templates, validate it, and deploy it locally using `puppet apply` (or via a Puppet Master).

---

## Requirements

- Linux VM (Ubuntu 22.04 or CentOS/RHEL 8/9) with `puppet-agent` installed
- `sudo` privileges
- Working internet access for package installation (`nginx`)

---

## Theory

Writing everything inside a single `site.pp` file becomes unmanageable for real servers. **Puppet modules** organize code into standardized subdirectories (`manifests/`, `files/`, `templates/`, `functions/`).

Splitting a module into `install.pp`, `config.pp`, and `service.pp` and orchestrating them from `init.pp` follows the **Contain / Anchor pattern**, making modules clean, testable, and reusable across environments.

---

## Procedure

### Step 1: Create the Module Directory Structure
Create a module named `webapp` inside `~/puppet-modules/webapp/`.

### Step 2: Add a Static File and an EPP Template
Create `files/styles.css` and `templates/index.html.epp`.

### Step 3: Create Subclasses (`install.pp`, `config.pp`, `service.pp`) and Main Class (`init.pp`)
Use OS family facts so the module works on both Ubuntu (`nginx` / `/var/www/html`) and CentOS/RHEL (`nginx` / `/usr/share/nginx/html`).

### Step 4: Validate All Manifests
Run `puppet parser validate` on every `.pp` file in `manifests/`.

### Step 5: Deploy the Module and Verify Web Output
Run `puppet apply` specifying `--modulepath`, then test the web server using `curl`.

---

## Commands and Configuration

Create the directory skeleton:

```bash
mkdir -p ~/puppet-modules/webapp/{manifests,templates,files}
```

Create static CSS file `~/puppet-modules/webapp/files/styles.css`:

```css
body { font-family: Arial, sans-serif; margin: 40px; background: #f4f6f8; }
h1 { color: #1b4f72; }
```

Create EPP template `~/puppet-modules/webapp/templates/index.html.epp`:

```epp
<%- | String $site_title, Integer $port | -%>
<!DOCTYPE html>
<html>
<head>
  <title><%= $site_title %></title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <h1><%= $site_title %></h1>
  <p>Configured by Puppet on host: <strong><%= $facts['networking']['hostname'] %></strong></p>
  <p>OS: <%= $facts['os']['name'] %> <%= $facts['os']['release']['full'] %> | Port: <%= $port %></p>
</body>
</html>
```

Create `~/puppet-modules/webapp/manifests/install.pp`:

```puppet
class webapp::install {
  package { 'nginx':
    ensure => installed,
  }
}
```

Create `~/puppet-modules/webapp/manifests/config.pp`:

```puppet
class webapp::config (
  String $site_title = $webapp::site_title,
  Integer $port      = $webapp::port,
) {
  $doc_root = $facts['os']['family'] ? {
    'Debian' => '/var/www/html',
    'RedHat' => '/usr/share/nginx/html',
    default  => '/var/www/html',
  }

  file { "${doc_root}/index.html":
    ensure  => file,
    content => epp('webapp/index.html.epp', {
      'site_title' => $site_title,
      'port'       => $port,
    }),
    mode    => '0644',
  }

  file { "${doc_root}/styles.css":
    ensure => file,
    source => 'puppet:///modules/webapp/styles.css',
    mode   => '0644',
  }
}
```

Create `~/puppet-modules/webapp/manifests/service.pp`:

```puppet
class webapp::service {
  service { 'nginx':
    ensure => running,
    enable => true,
  }
}
```

Create `~/puppet-modules/webapp/manifests/init.pp`:

```puppet
class webapp (
  String $site_title = 'INT333 Puppet Module Demo',
  Integer $port      = 80,
) {
  contain webapp::install
  contain webapp::config
  contain webapp::service

  Class['webapp::install']
  -> Class['webapp::config']
  ~> Class['webapp::service']
}
```

Validate and apply the module:

```bash
/opt/puppetlabs/bin/puppet parser validate ~/puppet-modules/webapp/manifests/*.pp

sudo /opt/puppetlabs/bin/puppet apply \
  --modulepath=~/puppet-modules \
  -e "class { 'webapp': site_title => 'INT333 Web Module' }"

curl -s http://localhost
```

*(To deploy via Puppet Master, copy `~/puppet-modules/webapp` into `/etc/puppetlabs/code/environments/production/modules/webapp` and add `include webapp` inside `site.pp`.)*

---

## Expected Output

*(Illustrative output)*

```text
Notice: Compiled catalog for node01.lab.local in environment production in 0.24 seconds
Notice: /Stage[main]/Webapp::Install/Package[nginx]/ensure: created
Notice: /Stage[main]/Webapp::Config/File[/var/www/html/index.html]/content: defined content as '{sha256}...'
Notice: /Stage[main]/Webapp::Config/File[/var/www/html/styles.css]/ensure: defined content as '{sha256}...'
Notice: /Stage[main]/Webapp::Service/Service[nginx]/ensure: ensure changed 'stopped' to 'running'
Notice: Applied catalog in 3.85 seconds

$ curl -s http://localhost
<!DOCTYPE html>
<html>
...
  <h1>INT333 Web Module</h1>
...
```

---

## Result

A modular, cross-OS Puppet module (`webapp`) was created with manifests, static files, and an EPP template, validated without syntax errors, and successfully deployed to serve a web page via Nginx.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `Could not find class webapp` | Wrong `--modulepath` or missing `init.pp` | Point `--modulepath` to the parent folder containing `webapp/`, not inside `webapp/`. |
| `Could not find template 'webapp/index.html.epp'` | Template placed in wrong path or filename typo | Place `.epp` files directly inside `webapp/templates/`. |
| `Could not retrieve information from environment production source(s) puppet:///modules/webapp/styles.css` | Static file missing or wrong module name in URI | Verify `webapp/files/styles.css` exists and module name matches URI. |
