# Terraform State, Modules, and Workspaces

## 1. Terraform State and State Management

Terraform tracks every real-world resource it creates inside a JSON file called **`terraform.tfstate`**.

### Why State Matters
- Maps HCL resource names (e.g., `aws_instance.web`) to real cloud IDs (e.g., `i-0987654321abcdef`).
- Stores metadata and dependencies so Terraform knows what to update or delete.
- Speeds up `plan` on large environments by caching resource attributes.

### Local vs Remote State
- **Local State (default):** Saved as `terraform.tfstate` on your laptop. Fine for solo student labs, dangerous for teams (two teammates running `apply` simultaneously can corrupt infrastructure).
- **Remote State (Backends):** Stores `terraform.tfstate` centrally (e.g., **AWS S3** + **DynamoDB** for **state locking**, Azure Blob Storage, GCS, or HCP Terraform).
  ```hcl
  terraform {
    backend "s3" {
      bucket         = "<YOUR_STATE_BUCKET>"
      key            = "int333/dev/terraform.tfstate"
      region         = "ap-south-1"
      dynamodb_table = "<YOUR_LOCK_TABLE>"
      encrypt        = true
    }
  }
  ```

### Terraform State Security (Critical!)
- **`terraform.tfstate` stores attributes in plain text**, including database passwords, generated private keys, or tokens!
- **Never commit `terraform.tfstate` or `terraform.tfstate.backup` to Git.** Always add them to `.gitignore`.
- Encrypt remote state buckets at rest (AES-256/KMS), enable bucket versioning, block public access, and restrict IAM permissions.
- Mark sensitive variables/outputs with `sensitive = true` so Terraform hides them from terminal logs (note: they still exist in state).

---

## 2. Terraform Modules

A **module** is a reusable folder of `.tf` files packaged together (similar to a Puppet module or programming function).
- **Root Module:** The directory where you run `terraform apply`.
- **Child Module:** A sub-directory (`./modules/vpc`) or remote registry module called via a `module` block.

```hcl
module "web_server" {
  source        = "./modules/webserver"
  instance_type = "t2.micro"
  env_name      = "staging"
}
```
Benefits: avoids copy-pasting VPC/EC2 blocks across projects and enforces organizational standards.

---

## 3. Terraform Workspaces

**Workspaces** allow you to manage multiple isolated state files (e.g., `dev`, `staging`, `prod`) using the **same** `.tf` configuration directory.

- Default workspace is named `default`.
- Each workspace maintains its own separate state under `terraform.tfstate.d/<workspace_name>/` (or separate prefixes in S3).
- You can reference the active workspace dynamically using `${terraform.workspace}`:
  ```hcl
  resource "aws_instance" "app" {
    ami           = "<AMI_ID>"
    instance_type = terraform.workspace == "prod" ? "t3.small" : "t2.micro"

    tags = {
      Name = "app-${terraform.workspace}"
    }
  }
  ```

---

## Important Exam Points

1. **State Locking** prevents two engineers from running `terraform apply` at the same time and corrupting `terraform.tfstate` (e.g., DynamoDB table with S3 backend, or S3 native lockfile `use_lockfile = true` in newer Terraform versions).
2. **`terraform.tfstate` must NEVER be pushed to Git** because it stores plaintext secrets and sensitive resource attributes.
3. **Modules** reuse code across projects; **Workspaces** isolate state files (`dev`, `qa`, `prod`) for the same codebase.
