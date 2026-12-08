# Using Ansible with Vagrant

## 1. Why Combine Vagrant and Ansible?

**Vagrant** (by HashiCorp) automates creating and tearing down local VirtualBox/libvirt virtual machines from a single text file called a **`Vagrantfile`**. Pairing Vagrant with Ansible lets you spin up a multi-VM lab (for example, 1 web server + 1 database server) in minutes and test Ansible playbooks in complete isolation before touching cloud servers.

---

## 2. How Vagrant Integrates with Ansible

Vagrant supports two Ansible provisioners:

1. **`ansible` (Control Node on Host):** Your Linux/macOS host runs `ansible-playbook` over SSH against the Vagrant VMs.
2. **`ansible_local` (Control Node inside Guest VM):** Useful on **Windows hosts** where Ansible does not run natively—Vagrant installs Ansible *inside* the guest VM and runs the playbook locally!

---

## 3. Example Multi-VM `Vagrantfile` with Ansible

```ruby
# Vagrantfile - Two Ubuntu VMs provisioned with Ansible
Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/jammy64"

  config.vm.define "web01" do |web|
    web.vm.hostname = "web01.lab.local"
    web.vm.network "private_network", ip: "192.168.56.21"
  end

  config.vm.define "db01" do |db|
    db.vm.hostname = "db01.lab.local"
    db.vm.network "private_network", ip: "192.168.56.22"

    # Run Ansible when db01 finishes booting
    db.vm.provision "ansible" do |ansible|
      ansible.playbook = "playbook.yml"
      ansible.groups = {
        "databases" => ["db01"]
      }
    end
  end
end
```

### Typical Vagrant + Ansible Workflow
```bash
vagrant up                 # Boot VMs and run Ansible provisioner automatically
vagrant provision          # Re-run Ansible playbook after editing playbook.yml
vagrant ssh web01          # SSH into VM to verify changes
vagrant destroy -f         # Cleanly delete lab VMs when done
```

> **Tip:** Vagrant automatically generates a temporary inventory file inside `.vagrant/provisioners/ansible/inventory/vagrant_ansible_inventory`, which you can also inspect or pass to manual `ansible` ad-hoc commands!

---

## Important Exam Points

- **Vagrant** manages local VM lifecycle (`vagrant up`, `vagrant ssh`, `vagrant provision`, `vagrant destroy`); **Ansible** configures software inside those VMs.
- Know the difference between `ansible` (runs on host) and `ansible_local` (runs inside guest VM, ideal for Windows hosts).
