# Practical 1: Install and Configure Ansible

## Aim

To install Ansible on an Ubuntu Linux (or CentOS/RHEL) Control Node, configure passwordless SSH key authentication to Managed Nodes, create `ansible.cfg`, and verify connectivity.

---

## Requirements

- **Control Node:** Ubuntu 22.04 LTS VM (or CentOS/RHEL 8/9) with `sudo` and internet access
- **Managed Node(s):** 1 or 2 Linux VMs on the same Host-Only VirtualBox network with OpenSSH server (`openssh-server`) and Python 3 installed

---

## Theory

Ansible does not require installing an agent on managed servers. Instead, the Control Node connects over SSH using a user account and SSH private key (`~/.ssh/id_ed25519` or `.pem`). Configuring `ansible.cfg` inside your project directory lets you define the default inventory file, remote user, and privilege escalation (`become`) settings cleanly per project.

---

## Procedure

### Step 1: Install Ansible on the Control Node
Install Ansible via Ubuntu `apt` PPA (or `pipx` / CentOS `dnf`). *(Full steps in [Ansible Installation Guide](../04-Installation/ansible-installation-guide.md).)*

### Step 2: Generate SSH Key Pair and Copy Public Key to Managed Nodes
Run `ssh-keygen` on the Control Node and copy the public key to Managed Nodes using `ssh-copy-id`.

### Step 3: Create Project Directory (`~/ansible-lab/`) with `ansible.cfg` and `hosts`
Configure default inventory path and SSH user.

### Step 4: Verify Setup with `ansible --version` and `ansible all -m ping`
Confirm Ansible reads the local `ansible.cfg` and receives `pong` from all managed nodes.

---

## Commands and Configuration

### 1. Install Ansible on Ubuntu 22.04 (Control Node)

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install -y ansible
ansible --version
```

### 2. Set Up SSH Key Authentication (Control Node -> Managed Nodes)

```bash
# Generate SSH key pair (press Enter for defaults)
ssh-keygen -t ed25519 -C "ansible-control"

# Copy public key to Managed Nodes (use your lab IP and username)
ssh-copy-id <REMOTE_USER>@<MANAGED_NODE_1_IP>
ssh-copy-id <REMOTE_USER>@<MANAGED_NODE_2_IP>

# Verify passwordless SSH login works
ssh <REMOTE_USER>@<MANAGED_NODE_1_IP> "python3 --version"
```

### 3. Configure `~/ansible-lab/ansible.cfg` and `~/ansible-lab/hosts`

```bash
mkdir -p ~/ansible-lab && cd ~/ansible-lab
```

Create `~/ansible-lab/ansible.cfg`:

```ini
[defaults]
inventory = ./hosts
remote_user = <REMOTE_USER>
host_key_checking = True
retry_files_enabled = False

[privilege_escalation]
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

Create `~/ansible-lab/hosts`:

```ini
[lab_nodes]
node1 ansible_host=<MANAGED_NODE_1_IP>
node2 ansible_host=<MANAGED_NODE_2_IP>
```

### 4. Test Ansible Connectivity

```bash
cd ~/ansible-lab
ansible --version
ansible all -m ping
```

---

## Expected Output

*(Illustrative output)*

```text
$ ansible --version
ansible [core 2.16.6]
  config file = /home/ubuntu/ansible-lab/ansible.cfg
  python version = 3.10.12

$ ansible all -m ping
node1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
node2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

## Result

Ansible was installed on the Control Node, SSH key-based authentication was established with Managed Nodes, `ansible.cfg` and `hosts` were configured, and connectivity was verified with the `ping` module.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `Permission denied (publickey,password)` | Public key not copied to target `~/.ssh/authorized_keys` | Re-run `ssh-copy-id <user>@<ip>` and check `~/.ssh` permissions (`700` on dir, `600` on `authorized_keys`). |
| `Host key verification failed` | Target IP not in `~/.ssh/known_hosts` | SSH once manually (`ssh <user>@<ip>`) or scan key via `ssh-keyscan <ip> >> ~/.ssh/known_hosts`. |
| `Missing sudo password` | Target user requires password for `sudo` | Pass `-K` (`--ask-become-pass`) or configure passwordless sudo (`NOPASSWD`) for lab user. |
