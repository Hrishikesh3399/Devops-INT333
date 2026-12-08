# Terraform with Ansible, Best Practices, and Security

## 1. Combining Terraform with Ansible

Terraform provisions the cloud machines and networking; Ansible connects over SSH to install packages, deploy apps, and configure services.

### Common Integration Patterns

1. **Generate Ansible Inventory from Terraform (`local_file` resource):**
   Terraform writes the newly provisioned EC2 public IP into an `inventory.ini` file, and then you run `ansible-playbook -i inventory.ini site.yml`.
   ```hcl
   resource "local_file" "ansible_inventory" {
     content  = "[web]\n${aws_instance.web.public_ip} ansible_user=ubuntu ansible_ssh_private_key_file=/path/to/key.pem\n"
     filename = "${path.module}/inventory.ini"
   }
   ```
2. **Dynamic Inventory (`aws_ec2` plugin):**
   Terraform tags EC2 instances (`Env = "dev", Role = "web"`), and Ansible queries the AWS API dynamically to discover matching IPs without maintaining static inventory files.
3. **`local-exec` Provisioner (Quick Labs Only):**
   Triggers `ansible-playbook` immediately after EC2 creation inside `aws_instance`. *(Note: HashiCorp marks provisioners as a last resort; running Ansible as the next CI/CD pipeline step or via `local_file` + CLI is cleaner and easier to debug.)*

---

## 2. Terraform Best Practices

1. **Always Run `terraform fmt` and `terraform validate`:** Keeps HCL formatting clean and catches syntax/type bugs early.
2. **Pin Provider and Module Versions:** Use `required_providers` version constraints (`~> 5.0`) so unexpected breaking upgrades don't break builds.
3. **Separate Environments:** Use remote backends + workspaces or separate directories (`envs/dev`, `envs/prod`).
4. **Use `.gitignore`:** Exclude `.terraform/`, `*.tfstate`, `*.tfstate.*`, `*.tfvars`, and crash logs.
5. **Tag Everything:** Apply consistent tags (`Project`, `Owner`, `Environment`) to every cloud resource for billing and cleanup.

---

## 3. Security Considerations & AWS Cost Prevention

### Security
- **Never commit credentials** (`AWS_ACCESS_KEY_ID`, `.pem` private keys, API tokens) to `.tf`, `.tfvars`, or Git history.
- Follow **Least Privilege IAM:** Give Terraform an IAM user/role with only the permissions it needs.
- Restrict SSH (`port 22`) in Security Groups to `<YOUR_PUBLIC_IP>/32` instead of `0.0.0.0/0`.
- Enable remote state encryption (`encrypt = true`) and restrict S3 bucket access.

### Preventing Unnecessary Cloud Charges (Important for Students!)
- Stick to **AWS Free Tier** eligible types (`t2.micro` or `t3.micro`, 8–30 GB `gp3`/`gp2` EBS).
- **Always run `terraform destroy`** as soon as you finish your practical/demo.
- Avoid leaving paid resources running accidentally (NAT Gateways, Elastic IPs detached from instances, Application Load Balancers, RDS instances).
- Set an **AWS Billing Alarm** (e.g., \$1 or \$5 alert) in the AWS Billing console.

---

## Important Exam Points

1. Terraform + Ansible workflow: Terraform provisions EC2 + Security Group -> exports IP/tags -> Ansible configures OS & deploys application over SSH.
2. Explain **4 Terraform security practices**: no hardcoded secrets, `.gitignore` for `.tfstate`/`.tfvars`, encrypted remote backend with locking, least-privilege IAM & tight security groups.
3. Know why `local-exec` provisioners are discouraged in production compared to decoupled CI/CD pipelines or dynamic inventories.
