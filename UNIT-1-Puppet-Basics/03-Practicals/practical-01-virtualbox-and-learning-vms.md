# Practical 1: Install VirtualBox and Import Learning VMs

## Aim

To install and configure Oracle VirtualBox on the host machine and import Puppet and Ansible learning virtual machines (VMs) for isolated DevOps lab practice.

---

## Requirements

- Host OS: Windows 10/11, Linux, or macOS (x86_64) with hardware virtualization enabled (`VT-x` / `AMD-V` in BIOS/UEFI)
- Minimum 8 GB RAM (16 GB recommended when running multiple VMs simultaneously)
- At least 30 GB free disk space
- Oracle VirtualBox installer and VirtualBox Extension Pack (optional)
- Pre-built VM appliance files (`.ova` / `.ovf`) or Ubuntu Server ISO (`22.04 LTS` / `24.04 LTS`)

---

## Theory

Running configuration management tools directly on your main OS can break system libraries or alter network settings. **VirtualBox** is a Type-2 hypervisor that lets you run multiple isolated Linux guest VMs on a single laptop.

Key VirtualBox concepts used in DevOps labs:
- **OVA / OVF Appliance:** Packaged virtual machine image containing disk, CPU/RAM settings, and pre-installed OS/tools.
- **NAT vs Host-Only Adapter:**
  - *NAT* gives the VM internet access to download packages (`apt`/`yum`).
  - *Host-Only Adapter* creates a private network between your host and VMs so VMs can talk to each other using static IPs (e.g., `192.168.56.10`, `192.168.56.11`).
- **Snapshots:** Saves the exact VM state before risky experiments so you can roll back in seconds.

---

## Procedure

### Step 1: Install VirtualBox
1. Download the VirtualBox installer from https://www.virtualbox.org/wiki/Downloads.
2. Run the installer with default options (on Ubuntu host: `sudo apt update && sudo apt install -y virtualbox`).
3. Verify CPU virtualization (`VT-x`/`AMD-V`) is enabled if 64-bit guest options do not appear.

### Step 2: Create a Host-Only Network (for VM-to-VM Communication)
1. Open VirtualBox -> **Tools** (or **File -> Tools**) -> **Network Manager**.
2. Under **Host-only Networks**, click **Create** (creates `vboxnet0` or `VirtualBox Host-Only Ethernet Adapter`).
3. Note the subnet (typically `192.168.56.0/24`).

### Step 3: Import Puppet and Ansible Learning VMs
1. Open VirtualBox -> **File -> Import Appliance**.
2. Browse and select your Puppet Learning VM `.ova` (and/or Ansible Learning VM `.ova`).
3. Review CPU (2 vCPUs) and RAM (at least 2048 MB for Puppet/Ubuntu VMs; 4096 MB if running Puppet Master).
4. Click **Finish** to import.
   - *(Alternative if no `.ova` is provided: Create two fresh Ubuntu 22.04 Server VMs named `puppet-master` and `puppet-agent` / `ansible-control`.)*

### Step 4: Configure Dual Network Adapters on Each VM
1. Select the VM -> **Settings -> Network**.
2. **Adapter 1:** Enable -> Attached to **NAT** (for internet/package downloads).
3. **Adapter 2:** Enable -> Attached to **Host-only Adapter** (`vboxnet0` / `VirtualBox Host-Only Ethernet Adapter`) for private lab SSH and Puppet/Ansible traffic.

### Step 5: Start VM and Take a Clean Snapshot
1. Power on the imported VM (**Start**).
2. Log in with the VM's default/lab credentials (or your created user).
3. Once verified, select **Machine -> Take Snapshot** and name it `clean-baseline`.

---

## Commands and Configuration

Check VirtualBox CLI and imported VMs from the host terminal (optional verification):

```bash
# Check VirtualBox version
VBoxManage --version

# List imported VMs
VBoxManage list vms

# List running VMs
VBoxManage list runningvms
```

Inside the Linux VM, verify both network interfaces are up:

```bash
ip addr show
ping -c 2 8.8.8.8
```

---

## Expected Output

*(Illustrative output)*

```text
$ VBoxManage --version
7.0.14r161095

$ VBoxManage list vms
"puppet-learning-vm" {a1b2c3d4-0000-1111-2222-333344445555}
"ansible-learning-vm" {b2c3d4e5-1111-2222-3333-444455556666}
```

---

## Result

Oracle VirtualBox was successfully installed and configured with NAT and Host-Only networking, and the Puppet and Ansible learning VMs were imported, booted, and snapshotted for lab experiments.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `VT-x is disabled in the BIOS` | Hardware virtualization disabled | Reboot into BIOS/UEFI and enable **Intel VT-x** or **AMD-V / SVM Mode**. |
| Only 32-bit OS options visible | Hyper-V / Virtualization conflict on Windows | Disable Windows Hyper-V / Memory Integrity or enable VT-x in BIOS. |
| VM has no internet access | Adapter 1 not set to NAT | Set **Adapter 1** to **NAT** and restart networking (`sudo netplan apply` on Ubuntu). |
| Cannot SSH from host to VM | Missing Host-Only Adapter | Add **Adapter 2** as **Host-only Adapter** and verify `ip addr` inside VM. |
