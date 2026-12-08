# Practical 3: Terraform and Ansible End-to-End Automation

## Aim

To build an end-to-end Infrastructure-as-Code and Configuration Management workflow where Terraform provisions an AWS EC2 instance and automatically generates an Ansible inventory file, followed by Ansible installing and configuring an Nginx web server on the instance, and finally tearing down all AWS resources cleanly.

---

## Requirements

- Terraform (`terraform version`) and Ansible (`ansible --version`) installed on the local control machine
- AWS credentials configured in environment (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`)
- AWS EC2 Key Pair (`.pem` file with `chmod 400 /path/to/<YOUR_KEY>.pem`)

---

## Theory

Terraform handles **Day-0 provisioning** (creating cloud networks, firewalls, and VMs), while Ansible handles **Day-1 configuration** (updating packages, deploying web servers, and managing services over SSH).

By using Terraform's `local_file` resource, Terraform writes the freshly allocated EC2 public IP directly into `inventory.ini` so Ansible can configure it immediately without manual copy-pasting.

---

## Procedure

### Step 1: Create the Project Directory (`~/tf-ansible-e2e/`)
Place both Terraform files (`main.tf`, `variables.tf`, `outputs.tf`) and the Ansible playbook (`setup_nginx.yml`) in the project folder.

### Step 2: Provision EC2 and Generate `inventory.ini` with Terraform
Run `terraform init` and `terraform apply`.

### Step 3: Wait for SSH Readiness and Run the Ansible Playbook
Verify connectivity with `ansible -i inventory.ini all -m ping`, then execute `ansible-playbook -i inventory.ini setup_nginx.yml`.

### Step 4: Verify the Deployed Web Server
Use `curl http://<EC2_PUBLIC_IP>` to confirm Nginx serves the custom page.

### Step 5: Destroy AWS Resources
Run `terraform destroy` immediately after verification to stop all AWS billing.

---

## Commands and Configuration

### 1. Terraform Configuration (`main.tf`)

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws   = { source = "hashicorp/aws", version = "~> 5.0" }
    local = { source = "hashicorp/local", version = "~> 2.5" }
  }
}

provider "aws" {
  region = "ap-south-1"
}

variable "key_name" {
  type = string
}

variable "private_key_path" {
  type        = string
  description = "Local path to SSH .pem key (e.g. /home/ubuntu/.ssh/lab.pem)"
}

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

resource "aws_security_group" "web_sg" {
  name = "int333-tf-ansible-sg"
  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["<YOUR_PUBLIC_IP>/32"]
  }
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t2.micro"
  key_name               = var.key_name
  vpc_security_group_ids = [aws_security_group.web_sg.id]
  tags = {
    Name = "INT333-TF-Ansible-Web"
  }
}

resource "local_file" "ansible_inventory" {
  content = <<-EOT
    [webservers]
    ${aws_instance.web.public_ip} ansible_user=ubuntu ansible_ssh_private_key_file=${var.private_key_path} ansible_ssh_common_args='-o StrictHostKeyChecking=no'
  EOT
  filename        = "${path.module}/inventory.ini"
  file_permission = "0600"
}

output "web_url" {
  value = "http://${aws_instance.web.public_ip}"
}
```

### 2. Ansible Playbook (`setup_nginx.yml`)

```yaml
---
- name: Configure Nginx Web Server on Terraform-Provisioned EC2
  hosts: webservers
  become: true

  tasks:
    - name: Update apt cache and install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true

    - name: Deploy custom index page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: |
          <h1>Provisioned by Terraform + Configured by Ansible</h1>
          <p>Host: {{ ansible_hostname }}</p>
        mode: "0644"
      notify: Restart nginx

    - name: Ensure nginx is started and enabled
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Restart nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

### 3. Execution and Cleanup Commands

```bash
# Step 1: Provision AWS EC2 + generate inventory.ini
terraform init
terraform apply -var="key_name=<YOUR_KEY_NAME>" -var="private_key_path=/path/to/<YOUR_KEY>.pem" -auto-approve

# Step 2: Wait ~20 seconds for SSH daemon on EC2, then test Ansible ping
ansible -i inventory.ini webservers -m ping

# Step 3: Run Ansible Playbook
ansible-playbook -i inventory.ini setup_nginx.yml

# Step 4: Verify HTTP response
curl -s http://<EC2_PUBLIC_IP>

# Step 5: MANDATORY CLEANUP to avoid AWS charges
terraform destroy -var="key_name=<YOUR_KEY_NAME>" -var="private_key_path=/path/to/<YOUR_KEY>.pem" -auto-approve
```

---

## Expected Output

*(Illustrative output)*

```text
$ ansible -i inventory.ini webservers -m ping
<EC2_PUBLIC_IP> | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

$ ansible-playbook -i inventory.ini setup_nginx.yml
PLAY [Configure Nginx Web Server on Terraform-Provisioned EC2] *****************
TASK [Update apt cache and install nginx] **************************************
changed: [<EC2_PUBLIC_IP>]
TASK [Deploy custom index page] ************************************************
changed: [<EC2_PUBLIC_IP>]
...
PLAY RECAP *********************************************************************
<EC2_PUBLIC_IP>            : ok=4    changed=3    unreachable=0    failed=0

$ curl -s http://<EC2_PUBLIC_IP>
<h1>Provisioned by Terraform + Configured by Ansible</h1>
<p>Host: ip-172-31-xx-xx</p>
```

---

## Result

End-to-end automation was achieved: Terraform provisioned the EC2 instance and Security Group and generated `inventory.ini`, Ansible installed and configured Nginx over SSH, HTTP access was verified, and all cloud resources were destroyed with `terraform destroy`.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `UNREACHABLE! Failed to connect to the host via ssh` | EC2 still booting or wrong `.pem` permissions | Wait 30 seconds after `apply`; run `chmod 400 /path/to/key.pem`; check SG port 22 CIDR. |
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | `.pem` file permissions too open | Run `chmod 400 /path/to/<YOUR_KEY>.pem`. |
| `apt` lock error during first task | Cloud-init running background `apt` on fresh Ubuntu EC2 | Wait 30s and re-run `ansible-playbook`, or add `retries: 5` / `delay: 10`. |
