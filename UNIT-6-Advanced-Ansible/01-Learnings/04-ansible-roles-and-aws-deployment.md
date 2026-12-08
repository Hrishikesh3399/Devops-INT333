# Ansible Roles and AWS Application Deployment

## 1. Ansible Roles

As playbooks grow past a few dozen lines, putting tasks, handlers, files, and templates in one YAML file gets messy. **Ansible Roles** organize automation into a standardized reusable directory layout (generated with `ansible-galaxy init <role_name>`).

### Standard Role Directory Layout
```text
roles/
└── webserver/
    ├── defaults/main.yml   # Lowest-priority default variables (e.g., port: 80)
    ├── vars/main.yml       # Higher-priority internal role variables
    ├── tasks/main.yml      # Main task list
    ├── handlers/main.yml   # Handlers notified by tasks
    ├── templates/          # Jinja2 templates (.j2)
    ├── files/              # Static files
    ├── meta/main.yml       # Author, license, role dependencies
    └── README.md
```

### Calling a Role in `site.yml`
```yaml
---
- name: Apply Webserver Role
  hosts: webservers
  become: true
  roles:
    - role: webserver
      vars:
        http_port: 8080
```
Reusable community roles and collections can be downloaded from **Ansible Galaxy** (`ansible-galaxy install ...`).

---

## 2. Ansible with AWS for Application Deployment

Ansible integrates with AWS through the **`amazon.aws`** collection (`boto3` and `botocore` Python libraries required on the Control Node).

### Prerequisites on Control Node
```bash
ansible-galaxy collection install amazon.aws
pip3 install boto3 botocore
```
Export AWS credentials via environment variables (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`) — never hardcode them inside playbooks!

### How AWS Deployment Works in Ansible
1. **Provision EC2 (Optional if Terraform isn't used):** Use `amazon.aws.ec2_security_group` and `amazon.aws.ec2_instance`.
2. **Discover Instances Dynamically (`aws_ec2` Inventory Plugin):**
   Instead of editing static IPs every time an EC2 restarts, configure `aws_ec2.yml`:
   ```yaml
   # aws_ec2.yml
   plugin: amazon.aws.aws_ec2
   regions:
     - ap-south-1
   filters:
     tag:Project: INT333-DevOps
     instance-state-name: running
   keyed_groups:
     - key: tags.Role
       prefix: role
   ```
3. **Deploy Application:** Run your `webserver` role against `role_web` (discovered dynamically) over SSH using your `.pem` key, and verify HTTP `200 OK`.

> **Billing Safety Note:** If you create EC2 instances with Ansible (`state: present`), tear them down afterward with `state: terminated` (or `terraform destroy` if Terraform provisioned them) to avoid AWS charges!

---

## Important Exam Points

1. Know all main subdirectories of an **Ansible Role**: `tasks/`, `handlers/`, `templates/`, `files/`, `vars/`, `defaults/`, `meta/`.
2. Remember variable precedence inside a role: `defaults/main.yml` is the **lowest** (meant to be overridden by users), whereas `vars/main.yml` is high priority.
3. Deploying to AWS with Ansible requires the **`amazon.aws` collection** and Python **`boto3`** library, and benefits from **`aws_ec2` dynamic inventory**.
