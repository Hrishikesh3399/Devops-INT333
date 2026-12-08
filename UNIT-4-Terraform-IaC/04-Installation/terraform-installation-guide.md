# Terraform Installation and Setup Guide

This guide covers installing Terraform on **Ubuntu Linux** and **CentOS / RHEL**, plus configuring AWS CLI credentials safely.

---

## 1. Prerequisites

- 64-bit Linux VM (Ubuntu 20.04/22.04/24.04 or CentOS/RHEL/Rocky 8/9)
- Internet access and `sudo` privileges
- Optional: AWS account + IAM access keys for cloud provisioning labs

---

## 2. Installation Steps

### On Ubuntu / Debian (`apt`)
```bash
sudo apt-get update
sudo apt-get install -y gnupg software-properties-common curl

# Add HashiCorp GPG key
curl -fsSL https://apt.releases.hashicorp.com/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg

# Add HashiCorp official apt repository
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

sudo apt-get update
sudo apt-get install -y terraform
```

### On CentOS / RHEL / Rocky Linux (`yum` / `dnf`)
```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo yum -y install terraform
```
*(Replace `yum` with `dnf` on RHEL/Rocky 8 & 9 if preferred.)*

---

## 3. Cloud Credentials Configuration (AWS Example)

Never put credentials inside `.tf` files. Use **one** of these safe methods:

### Option A: Environment Variables (Session-based)
```bash
export AWS_ACCESS_KEY_ID="<YOUR_AWS_ACCESS_KEY_ID>"
export AWS_SECRET_ACCESS_KEY="<YOUR_AWS_SECRET_ACCESS_KEY>"
export AWS_DEFAULT_REGION="ap-south-1"
```

### Option B: AWS CLI Profile (`~/.aws/credentials`)
Install AWS CLI v2 or run `aws configure`:
```bash
aws configure
# AWS Access Key ID [None]: <YOUR_AWS_ACCESS_KEY_ID>
# AWS Secret Access Key [None]: <YOUR_AWS_SECRET_ACCESS_KEY>
# Default region name [None]: ap-south-1
# Default output format [None]: json
```

### Enable Tab Autocomplete (Optional)
```bash
terraform -install-autocomplete
```

---

## 4. Verification

```bash
terraform version
terraform -help
```
Expected: prints `Terraform v1.x.x` without errors.

---

## 5. Troubleshooting

- **GPG key or `lsb_release` error on Ubuntu derivatives:** Replace `$(lsb_release -cs)` with the upstream Ubuntu codename (e.g., `jammy` for 22.04, `noble` for 24.04).
- **Behind a corporate/college proxy during `terraform init`:** Export `HTTPS_PROXY` and `HTTP_PROXY` before running `terraform init`.
- **Provider download timeout:** Retry `terraform init` or verify DNS (`ping -c 2 registry.terraform.io`).
