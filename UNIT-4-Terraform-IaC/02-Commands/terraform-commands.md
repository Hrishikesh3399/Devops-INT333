# Terraform – Command Reference

> **Note:** All sample outputs shown below are **illustrative**.

---

## 1. Check Terraform Version

- **Syntax:** `terraform version`
- **What it does:** Displays the installed Terraform CLI version and downloaded provider plugin versions.
- **Example:**
```bash
terraform version
```
- **Expected Output (Illustrative):**
```text
Terraform v1.9.5
on linux_amd64
+ provider registry.terraform.io/hashicorp/aws v5.65.0
```

---

## 2. Initialize Working Directory (`terraform init`)

- **Syntax:** `terraform init [-upgrade]`
- **What it does:** Downloads provider plugins, initializes modules, and configures the state backend. Must be run first in any new Terraform project.
- **Example:**
```bash
terraform init
```
- **Expected Output (Illustrative):**
```text
Initializing the backend...
Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 5.0"...
- Installing hashicorp/aws v5.65.0...
Terraform has been successfully initialized!
```

---

## 3. Format and Validate HCL Files (`fmt` & `validate`)

- **Syntax:**
  - `terraform fmt [-recursive]`
  - `terraform validate`
- **What it does:** `fmt` auto-formats `.tf` indentation/alignment; `validate` checks syntax and internal attribute consistency.
- **Example:**
```bash
terraform fmt
terraform validate
```
- **Expected Output (Illustrative):**
```text
main.tf
Success! The configuration is valid.
```

---

## 4. Preview Execution Plan (`terraform plan`)

- **Syntax:** `terraform plan [-out=tfplan] [-var="key=val"]`
- **What it does:** Dry-runs the configuration against current state and cloud APIs, showing resources to be created (`+`), modified (`~`), or destroyed (`-`).
- **Example:**
```bash
terraform plan
```
- **Expected Output (Illustrative):**
```text
Terraform will perform the following actions:

  # aws_instance.web will be created
  + resource "aws_instance" "web" {
      + ami           = "ami-0abcdef1234567890"
      + instance_type = "t2.micro"
    }

Plan: 1 to add, 0 to change, 0 to destroy.
```

---

## 5. Apply Infrastructure Changes (`terraform apply`)

- **Syntax:** `terraform apply [-auto-approve]`
- **What it does:** Prompts for `yes` (unless `-auto-approve` is passed) and creates/updates resources in the cloud, updating `terraform.tfstate`.
- **Example:**
```bash
terraform apply -auto-approve
```
- **Expected Output (Illustrative):**
```text
aws_instance.web: Creating...
aws_instance.web: Still creating... [10s elapsed]
aws_instance.web: Creation complete after 22s [id=i-0123456789abcdef0]

Apply complete! Resources: 1 added, 0 changed, 0 destroyed.
Outputs:
public_ip = "<EC2_PUBLIC_IP>"
```

---

## 6. Inspect State and Outputs (`state`, `show`, `output`)

- **Syntax:**
  - `terraform state list`
  - `terraform state show <resource_address>`
  - `terraform output [output_name]`
- **What it does:** Lists tracked resources in `terraform.tfstate`, displays detailed attributes, or prints defined outputs.
- **Example:**
```bash
terraform state list
terraform output public_ip
```
- **Expected Output (Illustrative):**
```text
aws_security_group.web_sg
aws_instance.web
"<EC2_PUBLIC_IP>"
```

---

## 7. Manage Workspaces (`terraform workspace`)

- **Syntax:**
  - `terraform workspace list`
  - `terraform workspace new <name>`
  - `terraform workspace select <name>`
- **What it does:** Creates, lists, or switches isolated state workspaces (`dev`, `staging`, `prod`).
- **Example:**
```bash
terraform workspace new dev
terraform workspace list
```
- **Expected Output (Illustrative):**
```text
Created and switched to workspace "dev"!
  default
* dev
```

---

## 8. Destroy Infrastructure (`terraform destroy`)

- **Syntax:** `terraform destroy [-auto-approve]`
- **What it does:** Deletes all cloud resources managed by the current workspace's state file. **Always run this after AWS labs to avoid charges!**
- **Example:**
```bash
terraform destroy
```
- **Expected Output (Illustrative):**
```text
Plan: 0 to add, 0 to change, 2 to destroy.
Do you really want to destroy all resources?
  Enter a value: yes
aws_instance.web: Destroying...
aws_instance.web: Destruction complete after 31s
Destroy complete! Resources: 2 destroyed.
```
