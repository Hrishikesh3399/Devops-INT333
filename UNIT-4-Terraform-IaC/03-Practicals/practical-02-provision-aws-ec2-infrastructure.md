# Practical 2: Provision Cloud Infrastructure on AWS EC2

## Aim

To write modular Terraform configuration files to provision an AWS Security Group and an Ubuntu EC2 instance, inspect state and outputs, and properly destroy all resources to avoid AWS billing charges.

---

## Requirements

- Terraform installed (`terraform version`)
- AWS account with IAM user access keys (configured via environment variables or `aws configure` — **never hardcode keys in `.tf` files**)
- An existing EC2 Key Pair in your chosen AWS region (e.g., `ap-south-1`)

---

## Theory

Provisioning cloud infrastructure with Terraform relies on the `hashicorp/aws` provider. Terraform resolves dependencies automatically: it creates the Security Group first, injects its ID into `aws_instance`, provisions the EC2 VM, and outputs the public IP.

> **Important Security & Billing Warning:**
> 1. Keep `terraform.tfstate` and `*.tfvars` out of Git (`.gitignore`).
> 2. Always run **`terraform destroy`** immediately after verifying your lab so `t2.micro` hours or public IPv4 charges do not accumulate.

---

## Procedure

### Step 1: Export AWS Credentials Safely in Terminal
Set `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_DEFAULT_REGION` as shell environment variables (or run `aws configure`).

### Step 2: Create the Terraform Configuration
Create `~/terraform-aws-ec2/` with `providers.tf`, `variables.tf`, `main.tf`, `outputs.tf`, and `.gitignore`.

### Step 3: Initialize, Plan, and Apply
Run `terraform init`, `terraform validate`, `terraform plan`, and `terraform apply`.

### Step 4: Verify on AWS and via SSH
Use `terraform output` to grab the public IP and test SSH/HTTP.

### Step 5: Clean Up All Resources (`terraform destroy`)
Destroy the EC2 instance and security group and confirm zero resources remain.

---

## Commands and Configuration

### 1. Export Credentials Using Placeholders (Terminal Only)

```bash
export AWS_ACCESS_KEY_ID="<YOUR_AWS_ACCESS_KEY_ID>"
export AWS_SECRET_ACCESS_KEY="<YOUR_AWS_SECRET_ACCESS_KEY>"
export AWS_DEFAULT_REGION="ap-south-1"
```

### 2. Project Files (`~/terraform-aws-ec2/`)

Create `.gitignore`:
```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
```

Create `providers.tf`:
```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}
```

Create `variables.tf`:
```hcl
variable "aws_region" {
  type    = string
  default = "ap-south-1"
}

variable "key_name" {
  type        = string
  description = "Existing AWS EC2 Key Pair name"
}

variable "allowed_ssh_cidr" {
  type        = string
  default     = "<YOUR_PUBLIC_IP>/32"
  description = "Restrict SSH to your public IP"
}
```

Create `main.tf`:
```hcl
# Dynamically fetch latest Ubuntu 22.04 LTS AMI from Canonical
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

resource "aws_security_group" "web_sg" {
  name        = "int333-lab-sg"
  description = "Allow SSH from my IP and HTTP from anywhere"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = [var.allowed_ssh_cidr]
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

  tags = {
    Name    = "int333-lab-sg"
    Project = "INT333-DevOps"
  }
}

resource "aws_instance" "web" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = "t2.micro"
  key_name               = var.key_name
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  tags = {
    Name    = "INT333-EC2-Lab"
    Project = "INT333-DevOps"
  }
}
```

Create `outputs.tf`:
```hcl
output "instance_id" {
  value = aws_instance.web.id
}

output "instance_public_ip" {
  value = aws_instance.web.public_ip
}
```

### 3. Execute, Verify, and Clean Up

```bash
terraform init
terraform validate
terraform plan -var="key_name=<YOUR_AWS_KEY_PAIR_NAME>" -var="allowed_ssh_cidr=<YOUR_PUBLIC_IP>/32"
terraform apply -var="key_name=<YOUR_AWS_KEY_PAIR_NAME>" -var="allowed_ssh_cidr=<YOUR_PUBLIC_IP>/32"

# Test SSH using placeholder key path and output IP
ssh -i /path/to/<YOUR_KEY>.pem ubuntu@<EC2_PUBLIC_IP>

# MANDATORY CLEANUP to prevent AWS billing!
terraform destroy -var="key_name=<YOUR_AWS_KEY_PAIR_NAME>" -var="allowed_ssh_cidr=<YOUR_PUBLIC_IP>/32"
```

---

## Expected Output

*(Illustrative output)*

```text
Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

Outputs:
instance_id = "i-0abc1234def567890"
instance_public_ip = "<EC2_PUBLIC_IP>"

# After cleanup:
Destroy complete! Resources: 2 destroyed.
```

---

## Result

An AWS Security Group and Ubuntu EC2 instance were provisioned declaratively with Terraform using dynamic AMI lookup and placeholder variables, verified, and cleanly destroyed to prevent unnecessary AWS charges.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `Error: No valid credential sources found` | AWS credentials not exported or invalid | Export `AWS_ACCESS_KEY_ID` & `AWS_SECRET_ACCESS_KEY` or run `aws configure`. |
| `InvalidKeyPair.NotFound` | Key pair does not exist in `ap-south-1` | Create/check the Key Pair in the exact same AWS region specified in `aws_region`. |
| `UnauthorizedOperation` | IAM user lacks EC2 permissions | Attach `AmazonEC2FullAccess` (for lab) or scoped EC2/VPC permissions to the IAM user. |
| `Error deleting security group: DependencyViolation` | EC2 still terminating | Wait 15–30 seconds and re-run `terraform destroy`. |
