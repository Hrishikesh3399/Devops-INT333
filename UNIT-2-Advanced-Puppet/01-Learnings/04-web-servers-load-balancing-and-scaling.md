# Web Server Monitoring, Load Balancing Clusters, and Scaling Puppet

## 1. Connecting Puppet Agent with Puppet Master

To connect a client node to a Puppet Master:
1. Ensure forward/reverse hostname resolution works (`/etc/hosts` or DNS) and port **8140/tcp** is open on the Master.
2. Set `server = <master_fqdn>` and `certname = <agent_fqdn>` in `/etc/puppetlabs/puppet/puppet.conf`.
3. Run `sudo puppet agent -t` on the Agent -> generates key + sends CSR to Master.
4. On the Master, run `sudo puppetserver ca list` and `sudo puppetserver ca sign --certname <agent_fqdn>`.
5. Run `sudo puppet agent -t` again on the Agent -> pulls and applies the catalog.

---

## 2. Monitoring Web Servers with Puppet

Puppet does not replace a monitoring server like Nagios, but it **automates configuring and monitoring web servers**:
- Ensures `apache2` / `nginx` packages, virtual hosts, and TLS configs stay intact (preventing config drift).
- Deploys monitoring agents (such as **Nagios NRPE** or **Prometheus Node Exporter**) across every web server consistently.
- Using **Exported Resources** (`@@nagios_service`), a web server node can automatically export its own Nagios check definition so the Nagios server picks it up and starts monitoring it automatically.

```puppet
# Conceptual example: Web node exports a Nagios HTTP check
@@nagios_service { "check_http_${facts['networking']['hostname']}":
  ensure              => present,
  use                 => 'generic-service',
  host_name           => $facts['networking']['fqdn'],
  service_description => 'HTTP Web Server',
  check_command       => 'check_http',
  target              => '/etc/nagios/conf.d/puppet_services.cfg',
}
```

---

## 3. Managing Load Balancing Clusters with Puppet

In a multi-tier web setup, a **load balancer** (HAProxy or Nginx) sits in front of multiple backend web servers. Puppet simplifies managing clusters in two ways:

1. **Role-based node classification in `site.pp`:**
   - Nodes matching `/^web\d+\.lab\.local$/` receive `role::webserver`.
   - Nodes matching `/^lb\d+\.lab\.local$/` receive `role::loadbalancer`.
2. **Dynamic backend discovery (PuppetDB + Exported Resources):**
   - Each backend web server exports a `haproxy::balancermember` resource containing its IP and port (`80`).
   - The HAProxy load balancer node collects all exported `Haproxy::Balancermember <<||>>` resources and regenerates `/etc/haproxy/haproxy.cfg` automatically whenever a new web server joins the cluster.

```mermaid
flowchart LR
    LB["Load Balancer (HAProxy via Puppet)"]
    W1["Web Server 1 (nginx)"]
    W2["Web Server 2 (nginx)"]
    PM["Puppet Master + PuppetDB"]

    W1 -- "Exports IP/Port" --> PM
    W2 -- "Exports IP/Port" --> PM
    PM -- "Collects Backend Pool" --> LB
    LB --> W1
    LB --> W2
```

---

## 4. Scaling a Puppet Environment

A single Puppet Server handles roughly a few hundred to ~1,000–2,000 nodes depending on CPU/RAM and catalog complexity. As infrastructure grows, you scale Puppet horizontally:

1. **Separate PuppetDB:** Move stored facts, catalogs, and reports off the Master onto a dedicated **PuppetDB** + PostgreSQL server.
2. **Dedicated CA + Multiple Compile Masters:**
   - One node acts as the **CA (Certificate Authority) Master**.
   - Multiple **Compile Masters** handle catalog compilation requests behind a TCP/HTTPS load balancer on port **8140**.
3. **Tuning JRuby Workers & JVM Heap:** Adjust `max-active-instances` in `puppetserver.conf` and `JAVA_ARGS` heap size based on available CPU cores.
4. **Stagger Agent Check-ins (`splay`):** Enable `splay = true` in `puppet.conf` so thousands of agents do not hit the Master at the exact same second.
5. **Code Management (`r10k` / Code Manager):** Sync Puppet environments directly from Git branches (`production`, `staging`, `dev`).

---

## Important Exam Points

- **Exported Resources (`@@resource` and `<<||>>`)** require **PuppetDB** and allow one node (e.g., web server) to share configuration with another node (e.g., load balancer or Nagios server).
- **Scaling strategies:** Separate PuppetDB, load-balanced **Compile Masters** behind a central CA, JVM/JRuby tuning, and `splay = true` to prevent thundering-herd spikes.
