# Practical 1: Install Terraform and Write Basic Configuration Files

## Aim

To install and configure Terraform on Ubuntu Linux (or CentOS/RHEL), write basic HCL configuration files (`main.tf`, `variables.tf`, `outputs.tf`) using the `local` provider, and execute the full Terraform lifecycle (`init`, `fmt`, `validate`, `plan`, `apply`, `destroy`).

---

## Requirements

- Linux VM (Ubuntu 22.04 or CentOS/RHEL 8/9) with internet access
- `sudo` privileges

---

## Theory

Before provisioning paid cloud resources on AWS/Azure/GCP, you can practice the complete Terraform workflow locally using the **`hashicorp/local`** provider (`local_file` resource). It behaves identically to cloud providers: Terraform tracks created files inside `terraform.tfstate`, detects manual file modifications (drift), and deletes managed files on `terraform destroy`.

---

## Procedure

### Step 1: Install Terraform
Add HashiCorp's official repository and install `terraform`. (See [Terraform Installation Guide](../04-Installation/terraform-installation-guide.md) for CentOS/RHEL details.)

### Step 2: Create a Project Directory and HCL Files
Create `~/terraform-basics/` with `providers.tf`, `variables.tf`, `main.tf`, and `outputs.tf`.

### Step 3: Initialize, Format, and Validate
Run `terraform init`, `terraform fmt`, and `terraform validate`.

### Step 4: Preview and Apply
Run `terraform plan` and `terraform apply`, then verify the generated file and `terraform.tfstate`.

### Step 5: Test Drift Detection and Clean Up
Modify or inspect the generated file, re-run `terraform plan`, and finally run `terraform destroy`.

---

## Commands and Configuration

### 1. Quick Install on Ubuntu 22.04

```bash
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common curl
curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt-get update && sudo apt-get install -y terraform
terraform -version
```

### 2. Create Basic Configuration Files

```bash
mkdir -p ~/terraform-basics && cd ~/terraform-basics
```

Create `providers.tf`:
```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    local = {
      source  = "hashicorp/local"
      version = "~> 2.5"
    }
  }
}
```

Create `variables.tf`:
```hcl
variable "student_env" {
  type        = string
  default     = "lab-practice"
  description = "Environment label written to the file"
}
```

Create `main.tf`:
```hcl
resource "local_file" "devops_note" {
  filename = "${path.module}/generated_info.txt"
  content  = "INT333 DevOps - Terraform Basic Config\nEnvironment: ${var.student_env}\n"
}
```

Create `outputs.tf`:
```hcl
output "created_file_path" {
  value = local_file.devops_note.filename
}
```

### 3. Run the Terraform Lifecycle

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply -auto-approve

cat generated_info.txt
terraform state list
terraform output

# Cleanup
terraform destroy -auto-approve
```

---

## Expected Output

*(Illustrative output)*

```text
$ terraform apply -auto-approve
local_file.devops_note: Creating...
local_file.devops_note: Creation complete after 0s [id=8f4e2a1c...]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.

Outputs:
created_file_path = "./generated_info.txt"

$ cat generated_info.txt
INT333 DevOps - Terraform Basic Config
Environment: lab-practice

$ terraform destroy -auto-approve
Destroy complete! Resources: 1 destroyed.
```

---

## Result

Terraform was installed and verified, basic multi-file HCL configurations were written using variables and outputs, and the complete Terraform lifecycle (`init -> plan -> apply -> destroy`) was executed successfully.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `Error: Inconsistent dependency lock file` | Provider versions changed after initial `init` | Run `terraform init -upgrade`. |
| `Error: Reference to undeclared input variable` | Variable used in `main.tf` not declared in `variables.tf` | Add the missing `variable "..." {}` block in `variables.tf`. |
| `terraform: command not found` | Repo GPG/apt step failed | Verify `/etc/apt/sources.list.d/hashicorp.list` and re-run `sudo apt-get update`. |
