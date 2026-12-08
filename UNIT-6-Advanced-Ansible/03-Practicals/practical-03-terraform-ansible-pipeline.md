# Practical 3: Terraform and Ansible End-to-End Application Pipeline

## Aim

To execute an end-to-end DevOps pipeline combining **Terraform** (for AWS infrastructure provisioning and inventory export) and **Ansible** (using Roles, variables, prompts, and handlers) to deploy a configured web application, verify it, and tear down all AWS resources cleanly.

---

## Requirements

- Terraform (`terraform version`) and Ansible (`ansible --version`) installed
- AWS credentials exported (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`)
- Existing AWS EC2 Key Pair (`.pem` with `chmod 400`)

---

## Theory

Compared to using Ansible alone to provision EC2, combining **Terraform + Ansible** gives you Terraform's state tracking (`terraform.tfstate`), plan preview (`terraform plan`), and guaranteed single-command cleanup (`terraform destroy`) alongside Ansible's rich Role ecosystem, Jinja2 templates, `vars_prompt`, and handlers.

> **Cross-Reference:** See also [Unit 4 Practical 3](../../UNIT-4-Terraform-IaC/03-Practicals/practical-03-terraform-ansible-end-to-end.md) for the Terraform-focused view of this integration.

---

## Procedure

### Step 1: Create Project Directory (`~/e2e-pipeline/`)
Organize into `infra/` (Terraform `.tf` files) and `config/` (Ansible playbook + `roles/`).

### Step 2: Provision Infrastructure with Terraform (`infra/`)
Run `terraform init` and `terraform apply` to create the Security Group, EC2 instance, and `../config/inventory.ini`.

### Step 3: Run Ansible Role Playbook with Interactive Prompt (`config/`)
Execute `ansible-playbook -i inventory.ini site.yml` (entering environment banner via `vars_prompt`).

### Step 4: Verify Application via HTTP (`curl`)
Confirm the deployed web page renders the prompted environment label.

### Step 5: Destroy Infrastructure with Terraform
Run `terraform destroy` inside `infra/` to delete both the EC2 instance and Security Group completely.

---

## Commands and Configuration

```bash
mkdir -p ~/e2e-pipeline/{infra,config/roles/webapp/{tasks,handlers,templates}}
```

### 1. Terraform Infrastructure (`~/e2e-pipeline/infra/main.tf`)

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

variable "key_name" { type = string }
variable "private_key_path" { type = string }

data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

resource "aws_security_group" "app_sg" {
  name = "int333-e2e-app-sg"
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

resource "aws_instance" "app" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t2.micro"
  key_name               = var.key_name
  vpc_security_group_ids = [aws_security_group.app_sg.id]
  tags = { Name = "INT333-E2E-App" }
}

resource "local_file" "inventory" {
  filename        = "${path.module}/../config/inventory.ini"
  file_permission = "0600"
  content         = <<-EOT
    [app_servers]
    ${aws_instance.app.public_ip} ansible_user=ubuntu ansible_ssh_private_key_file=${var.private_key_path} ansible_ssh_common_args='-o StrictHostKeyChecking=no'
  EOT
}

output "app_public_ip" {
  value = aws_instance.app.public_ip
}
```

### 2. Ansible Role & Playbook (`~/e2e-pipeline/config/`)

`roles/webapp/templates/index.html.j2`:
```html
<h1>INT333 E2E Pipeline - {{ env_banner }}</h1>
<p>Server: {{ ansible_facts['hostname'] }} ({{ ansible_facts['default_ipv4']['address'] }})</p>
```

`roles/webapp/tasks/main.yml`:
```yaml
---
- name: Install Nginx
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true

- name: Deploy app template
  ansible.builtin.template:
    src: index.html.j2
    dest: /var/www/html/index.html
    mode: "0644"
  notify: Restart nginx

- name: Start Nginx
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

`roles/webapp/handlers/main.yml`:
```yaml
---
- name: Restart nginx
  ansible.builtin.service:
    name: nginx
    state: restarted
```

`site.yml`:
```yaml
---
- name: Configure Web Application on Terraform EC2
  hosts: app_servers
  become: true

  vars_prompt:
    - name: env_banner
      prompt: "Enter environment banner (e.g., STAGING or PROD)"
      private: false
      default: "STAGING"

  roles:
    - webapp
```

### 3. Execute Pipeline and Tear Down

```bash
# 1. Provision AWS infra with Terraform
cd ~/e2e-pipeline/infra
terraform init
terraform apply -var="key_name=<YOUR_KEY_NAME>" -var="private_key_path=/path/to/<YOUR_KEY>.pem" -auto-approve

# 2. Wait ~20s for SSH, then run Ansible playbook
cd ~/e2e-pipeline/config
ansible-playbook -i inventory.ini site.yml

# 3. Verify live web app
curl -s http://<EC2_PUBLIC_IP>

# 4. MANDATORY CLEANUP to prevent AWS billing!
cd ~/e2e-pipeline/infra
terraform destroy -var="key_name=<YOUR_KEY_NAME>" -var="private_key_path=/path/to/<YOUR_KEY>.pem" -auto-approve
```

---

## Expected Output

*(Illustrative output)*

```text
$ ansible-playbook -i inventory.ini site.yml
Enter environment banner (e.g., STAGING or PROD) [STAGING]: PROD
PLAY [Configure Web Application on Terraform EC2] ******************************
...
PLAY RECAP *********************************************************************
<EC2_PUBLIC_IP>            : ok=4    changed=3    unreachable=0    failed=0

$ curl -s http://<EC2_PUBLIC_IP>
<h1>INT333 E2E Pipeline - PROD</h1>
<p>Server: ip-172-31-xx-xx (172.31.xx.xx)</p>

$ terraform destroy ...
Destroy complete! Resources: 3 destroyed.
```

---

## Result

The Terraform and Ansible end-to-end pipeline provisioned AWS EC2 infrastructure, exported a dynamic local inventory, configured Nginx via an Ansible Role with interactive prompts and handlers, verified HTTP output, and destroyed all AWS resources cleanly.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `inventory.ini` not found when running `ansible-playbook` | Ran `ansible-playbook` before `terraform apply` or from wrong folder | Run `terraform apply` in `infra/` first, then run `ansible-playbook` inside `config/`. |
| `Permission denied (publickey)` | Wrong `key_name` vs `private_key_path` pair | Ensure `private_key_path` points to the exact `.pem` matching AWS `key_name`. |
| AWS charges still accruing after lab | Forgot `terraform destroy` | Run `terraform destroy` and double-check EC2 console in `ap-south-1`. |
