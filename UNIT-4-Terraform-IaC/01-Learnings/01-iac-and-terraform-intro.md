# Infrastructure as Code (IaC) and Introduction to Terraform

## 1. What is Infrastructure as Code (IaC)?

**Infrastructure as Code (IaC)** is the practice of defining, provisioning, and managing cloud and on-premise infrastructure (VPCs, subnets, security groups, VMs, load balancers, databases) using machine-readable configuration files instead of clicking through cloud web consoles.

### Benefits of IaC
- **Speed & Automation:** Spin up an entire multi-tier VPC + EC2 + RDS environment in minutes.
- **Version Control (Git):** Track every infrastructure change via pull requests and roll back if needed.
- **Consistency Across Environments:** Replicate identical `dev`, `staging`, and `prod` environments without manual "click-ops" mistakes.
- **Self-Documenting:** `.tf` files serve as live architecture documentation.
- **Cost Control:** Tear down test environments completely with one command (`terraform destroy`) when lab work ends.

### Common Use Cases
- Multi-cloud provisioning (AWS, Azure, GCP)
- Disposable test/staging environments
- Kubernetes cluster & VPC networking setup
- Disaster recovery (rebuilding an entire region from code)

---

## 2. Introduction to Terraform

**Terraform** (created by HashiCorp) is an open-source, **declarative** IaC tool written in Go. You write configurations in **HCL (HashiCorp Configuration Language)** inside `.tf` files.

> **Terraform vs Configuration Management (Puppet/Ansible):**
> - **Terraform** excels at **provisioning infrastructure** (creating VPCs, EC2 instances, S3 buckets, DNS records).
> - **Ansible / Puppet** excel at **configuring software inside** those servers (installing Nginx, managing files, restarting services).
> In real DevOps pipelines, they work together!

---

## 3. Terraform Architecture and Workflow

### Architecture
Terraform has two main layers:
1. **Terraform Core:** Reads `.tf` files, builds the **resource dependency graph**, compares desired state against **Terraform State (`terraform.tfstate`)**, and creates an execution plan.
2. **Providers (Plugins):** Downloaded during `terraform init` (e.g., `hashicorp/aws`, `hashicorp/azurerm`, `hashicorp/google`, `hashicorp/local`). Providers translate HCL resources into cloud REST API calls.

### Core Workflow (`Write -> Init -> Plan -> Apply -> Destroy`)

```mermaid
flowchart LR
    W["1. Write (.tf HCL files)"] --> I["2. terraform init (Download Providers)"]
    I --> P["3. terraform plan (Preview Changes)"]
    P --> A["4. terraform apply (Create/Update Cloud Resources)"]
    A --> S["State Updated (terraform.tfstate)"]
    S --> D["5. terraform destroy (Clean Up Resources)"]
```

1. **Write:** Author `.tf` files describing desired cloud resources.
2. **Initialize (`terraform init`):** Downloads provider plugins into `.terraform/` and initializes the backend.
3. **Plan (`terraform plan`):** Performs a dry-run diff between your `.tf` code, `terraform.tfstate`, and live cloud resources (`+` create, `~` update in-place, `-` destroy, `-/+` replace).
4. **Apply (`terraform apply`):** Calls cloud APIs to make live infrastructure match the plan and writes the new state to `terraform.tfstate`.
5. **Destroy (`terraform destroy`):** Tears down all resources tracked in the state file.

---

## Important Exam Points

1. Terraform is **declarative** and **cloud-agnostic** (supports AWS, Azure, GCP, Kubernetes, etc. via Providers).
2. Always run `terraform plan` before `terraform apply` to verify whether a change will modify in-place (`~`) or destroy-and-recreate (`-/+`) a live server.
3. Understand the clear division of responsibility: **Terraform = Provisioning**, **Ansible/Puppet = Configuration Management**.
