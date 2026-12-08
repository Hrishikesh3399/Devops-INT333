# Terraform Configuration Files, Dependencies, and Multi-Cloud Provisioning

## 1. Standard Terraform Configuration Files

Terraform loads all `.tf` files in the current working directory together as a single configuration. By convention, teams split code into:

- `providers.tf` (or `terraform.tf`): Required Terraform version, providers, and backend block.
- `main.tf`: Core resource definitions.
- `variables.tf`: Input variable declarations (`variable "..." {}`).
- `terraform.tfvars`: Actual variable values (never commit secrets in `.tfvars`!).
- `outputs.tf`: Values printed after `apply` (like public IP or DNS name).

### HCL Resource & Variable Syntax
```hcl
variable "instance_type" {
  type        = string
  default     = "t2.micro"
  description = "EC2 instance size"
}

output "server_ip" {
  value = aws_instance.web.public_ip
}
```

---

## 2. Resources and Dependencies

A `resource` block declares an infrastructure object:
`resource "<PROVIDER>_<TYPE>" "<LOCAL_NAME>" { ... }`

Terraform builds a **DAG (Directed Acyclic Graph)** to determine creation order:

1. **Implicit Dependency (Recommended):** Referencing an attribute of another resource (e.g., `vpc_security_group_ids = [aws_security_group.web_sg.id]`) tells Terraform to create `web_sg` before `web`.
2. **Explicit Dependency (`depends_on`):** Used when one resource relies on another indirectly without referencing an attribute:
   ```hcl
   resource "aws_instance" "app" {
     ami           = "ami-0abcdef1234567890"
     instance_type = "t2.micro"
     depends_on    = [aws_s3_bucket.app_assets]
   }
   ```

---

## 3. Provisioning Infrastructure Across AWS, Azure, and GCP

### A. AWS Example (EC2 Instance + Security Group)
```hcl
provider "aws" {
  region = "ap-south-1"
  # Credentials read from AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY or ~/.aws/credentials
}

resource "aws_security_group" "web_sg" {
  name        = "int333-web-sg"
  description = "Allow SSH and HTTP"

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
  ami                    = "<UBUNTU_AMI_ID>"
  instance_type          = "t2.micro"
  key_name               = "<YOUR_AWS_KEY_PAIR_NAME>"
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  tags = {
    Name = "INT333-Terraform-Web"
  }
}
```

### B. Azure Example (Resource Group + Linux VM / VNet)
```hcl
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "lab" {
  name     = "int333-devops-rg"
  location = "Central India"
}

resource "azurerm_virtual_network" "lab_vnet" {
  name                = "int333-vnet"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.lab.location
  resource_group_name = azurerm_resource_group.lab.name
}
```

### C. GCP Example (Compute Engine VM)
```hcl
provider "google" {
  project = "<YOUR_GCP_PROJECT_ID>"
  region  = "asia-south1"
  zone    = "asia-south1-a"
}

resource "google_compute_instance" "lab_vm" {
  name         = "int333-gcp-vm"
  machine_type = "e2-micro"

  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-12"
    }
  }

  network_interface {
    network = "default"
    access_config {} # Ephemeral public IP
  }
}
```

> **Important:** Although Terraform uses HCL for all three clouds, **resource types and arguments are provider-specific** (`aws_instance` vs `azurerm_linux_virtual_machine` vs `google_compute_instance`).

---

## Important Exam Points

- **Implicit dependencies** via attribute interpolation (`aws_security_group.web_sg.id`) are preferred over `depends_on`; use `depends_on` only for hidden dependencies.
- `terraform destroy` reverses the dependency graph (destroys the EC2 instance *before* destroying its security group).
- Never hardcode AWS/Azure/GCP access keys inside `.tf` files—use environment variables or CLI credential profiles.
