# Practical 2: Puppet Master–Agent Architecture and Certificate Exchange

## Aim

To connect a Puppet Agent node to a Puppet Master (Server), perform mutual SSL certificate signing via the Puppet Certificate Authority (CA), and pull a catalog from Master to Agent.

---

## Requirements

- Two Linux VMs on the same VirtualBox Host-Only network (e.g., `192.168.56.0/24`):
  - **VM 1 (Master):** `puppetmaster.lab.local` (2–4 GB RAM, `puppetserver` installed)
  - **VM 2 (Agent):** `agent01.lab.local` (1 GB RAM, `puppet-agent` installed)
- Synchronized system clocks (`timedatectl set-ntp true`)
- TCP port **8140** reachable from Agent to Master

---

## Theory

Puppet secures Master–Agent communication using **mutual TLS (mTLS)**:
1. When `puppet agent -t` runs for the first time, the Agent generates a private/public key pair and sends a **Certificate Signing Request (CSR)** to the Master's CA.
2. The Master does **not** trust unknown nodes automatically. An administrator verifies the node's fingerprint and signs the CSR using `puppetserver ca sign`.
3. Once signed, the Agent downloads its signed certificate and can securely authenticate to request its compiled catalog on every run.

---

## Procedure

### Step 1: Configure Hostname Resolution (`/etc/hosts`) on Both VMs
Map the private lab IPs to FQDNs on both Master and Agent.

### Step 2: Configure Master (`puppetserver`) and Open Port 8140
Set `certname` and `server` in `puppet.conf`, create a test `site.pp`, and start `puppetserver`.

### Step 3: Configure Agent (`puppet.conf`)
Set `server = puppetmaster.lab.local` and `certname = agent01.lab.local`.

### Step 4: Trigger CSR from Agent and Sign on Master
Run `puppet agent -t` on Agent, list & sign the CSR on Master.

### Step 5: Pull and Apply Catalog on Agent
Run `puppet agent -t` again on Agent and verify the resource from `site.pp` was created.

---

## Commands and Configuration

### 1. `/etc/hosts` on Both VMs (Use Your Actual Lab IPs)

```text
<MASTER_IP> puppetmaster.lab.local puppetmaster puppet
<AGENT_IP>  agent01.lab.local agent01
```

### 2. On Puppet Master (`puppetmaster.lab.local`)

Edit `/etc/puppetlabs/puppet/puppet.conf`:

```ini
[main]
certname = puppetmaster.lab.local
server = puppetmaster.lab.local
environment = production
```

Create `/etc/puppetlabs/code/environments/production/manifests/site.pp`:

```puppet
node 'agent01.lab.local' {
  file { '/tmp/master_verified.txt':
    ensure  => file,
    content => "Catalog pulled from Puppet Master by ${facts['networking']['fqdn']}\n",
    mode    => '0644',
  }
}
```

Open port `8140` and start `puppetserver`:

```bash
# Ubuntu firewall:
sudo ufw allow 8140/tcp
# CentOS/RHEL firewall:
# sudo firewall-cmd --add-port=8140/tcp --permanent && sudo firewall-cmd --reload

sudo systemctl enable --now puppetserver
```

### 3. On Puppet Agent (`agent01.lab.local`)

Edit `/etc/puppetlabs/puppet/puppet.conf`:

```ini
[main]
certname = agent01.lab.local
server = puppetmaster.lab.local
environment = production
```

Request certificate signing (first run):

```bash
sudo /opt/puppetlabs/bin/puppet agent -t
```

### 4. On Puppet Master: List and Sign Certificate

```bash
sudo /opt/puppetlabs/bin/puppetserver ca list
sudo /opt/puppetlabs/bin/puppetserver ca sign --certname agent01.lab.local
```

### 5. On Puppet Agent: Pull Signed Cert & Apply Catalog

```bash
sudo /opt/puppetlabs/bin/puppet agent -t
cat /tmp/master_verified.txt
```

---

## Expected Output

*(Illustrative output)*

```text
# Agent first run (before signing):
Info: Creating a new RSA SSL key for agent01.lab.local
Info: csr_attributes file loading from /etc/puppetlabs/puppet/csr_attributes.yaml
Info: Creating a new SSL certificate request for agent01.lab.local
Info: Certificate Request fingerprint (SHA256): 9A:4B:7C:...
Exiting; no certificate found and waitforcert is disabled

# Master ca list & sign:
Requested Certificates:
    agent01.lab.local    (SHA256)  9A:4B:7C:...
Successfully signed certificate request for agent01.lab.local

# Agent second run (after signing):
Info: Downloaded certificate for agent01.lab.local from https://puppetmaster.lab.local:8140/puppet-ca/v1
Notice: /Stage[main]/Main/Node[agent01.lab.local]/File[/tmp/master_verified.txt]/ensure: defined content as '{sha256}...'
Notice: Applied catalog in 0.42 seconds
```

---

## Result

The Puppet Agent successfully connected to the Puppet Master over port 8140, completed CA certificate exchange, and retrieved and applied its node-specific catalog.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `Connection refused - connect(2) for "puppetmaster.lab.local" port 8140` | `puppetserver` stopped or firewall blocking 8140 | Check `sudo systemctl status puppetserver` and allow `8140/tcp`. |
| `certificate verify failed` | Host clock skew or mismatched `certname` | Sync time (`timedatectl set-ntp true`); clean cert on both sides if renamed (`puppetserver ca clean` & `puppet ssl clean`). |
| `Could not find node 'agent01.lab.local'` | `site.pp` node name does not match `certname` | Verify `puppet config print certname` on Agent matches `node '...'` in `site.pp`. |
