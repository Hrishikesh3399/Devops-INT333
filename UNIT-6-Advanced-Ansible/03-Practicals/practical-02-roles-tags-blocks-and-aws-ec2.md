# Practical 2: Roles, Tags, Blocks, and Deploying Applications on AWS EC2

## Aim

To structure an application deployment using an Ansible Role, tags, and error-handling blocks (`block`/`rescue`/`always`), and deploy a sample web application onto an AWS EC2 instance.

---

## Requirements

- Control Node with Ansible installed, `amazon.aws` collection, and Python `boto3` (`pip3 install boto3 botocore`)
- AWS credentials exported in terminal (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`)
- An existing AWS EC2 Key Pair (`.pem` file) and Ubuntu AMI ID in your target region

---

## Theory

Real-world Ansible deployments use **Roles** to separate tasks, handlers, defaults, and templates into modular folders. Adding **Tags** lets operators run only deployment tasks (`--tags deploy`) without reinstalling packages, while **Blocks (`block`/`rescue`/`always`)** gracefully catch failures and clean up temporary artifacts.

Using `amazon.aws.ec2_instance` (or dynamic inventory `aws_ec2`), Ansible can provision an EC2 instance, add it dynamically to an in-memory host group (`add_host`), deploy the role, and later terminate the EC2 instance cleanly.

---

## Procedure

### Step 1: Install AWS Dependencies and Create Role Skeleton
Install `amazon.aws` + `boto3` and initialize `roles/node_webapp` with `ansible-galaxy init`.

### Step 2: Populate Role Files (`defaults`, `tasks`, `handlers`, `templates`)
Use `block`/`rescue`/`always` and `tags:` inside `roles/node_webapp/tasks/main.yml`.

### Step 3: Write `deploy_aws.yml` and `cleanup_aws.yml`
- `deploy_aws.yml`: Provisions a `t2.micro` EC2 + Security Group, waits for SSH, and applies the `node_webapp` role.
- `cleanup_aws.yml`: Terminates the tagged EC2 instance so AWS charges do not accumulate.

### Step 4: Run Deployment, Test Tags & HTTP, and Clean Up
Verify `curl http://<EC2_PUBLIC_IP>`, test `--tags deploy`, and execute `cleanup_aws.yml`.

---

## Commands and Configuration

### 1. Prerequisites and Role Creation

```bash
ansible-galaxy collection install amazon.aws
pip3 install boto3 botocore

export AWS_ACCESS_KEY_ID="<YOUR_AWS_ACCESS_KEY_ID>"
export AWS_SECRET_ACCESS_KEY="<YOUR_AWS_SECRET_ACCESS_KEY>"
export AWS_DEFAULT_REGION="ap-south-1"

mkdir -p ~/ansible-aws-role/roles && cd ~/ansible-aws-role
ansible-galaxy init roles/node_webapp
```

### 2. Role Files

`roles/node_webapp/defaults/main.yml`:
```yaml
---
webapp_title: "INT333 AWS EC2 Ansible Role App"
webapp_port: 80
```

`roles/node_webapp/templates/app.html.j2`:
```html
<!DOCTYPE html>
<html>
<head><title>{{ webapp_title }}</title></head>
<body>
  <h1>{{ webapp_title }}</h1>
  <p>Running on AWS EC2 host: {{ ansible_facts['hostname'] }}</p>
</body>
</html>
```

`roles/node_webapp/handlers/main.yml`:
```yaml
---
- name: Reload nginx
  ansible.builtin.service:
    name: nginx
    state: reloaded
```

`roles/node_webapp/tasks/main.yml`:
```yaml
---
- name: Install Nginx web server
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: true
  tags: [install]

- name: Deploy web application safely with block/rescue/always
  tags: [deploy]
  block:
    - name: Render application HTML
      ansible.builtin.template:
        src: app.html.j2
        dest: /var/www/html/index.html
        mode: "0644"
      notify: Reload nginx

    - name: Ensure Nginx is running
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  rescue:
    - name: Log deployment failure message
      ansible.builtin.debug:
        msg: "Web deployment failed on {{ inventory_hostname }}! Check Nginx logs."

  always:
    - name: Record deployment timestamp
      ansible.builtin.copy:
        content: "Last deployment attempt on {{ ansible_facts['date_time']['iso8601'] }}\n"
        dest: /var/log/int333_deploy.log
        mode: "0644"
```

### 3. AWS Provision + Deploy Playbook (`deploy_aws.yml`)

```yaml
---
- name: Provision AWS EC2 Instance for INT333
  hosts: localhost
  connection: local
  gather_facts: false

  vars:
    aws_region: "ap-south-1"
    key_name: "<YOUR_AWS_KEY_PAIR_NAME>"
    ssh_key_path: "/path/to/<YOUR_KEY>.pem"
    ubuntu_ami: "<UBUNTU_2204_AMI_ID>"

  tasks:
    - name: Create Security Group allowing SSH and HTTP
      amazon.aws.ec2_security_group:
        name: int333-ansible-ec2-sg
        description: Allow SSH from my IP and HTTP
        region: "{{ aws_region }}"
        rules:
          - proto: tcp
            ports: [22]
            cidr_ip: "<YOUR_PUBLIC_IP>/32"
          - proto: tcp
            ports: [80]
            cidr_ip: "0.0.0.0/0"

    - name: Launch t2.micro EC2 instance
      amazon.aws.ec2_instance:
        name: "INT333-Ansible-Web"
        key_name: "{{ key_name }}"
        instance_type: t2.micro
        image_id: "{{ ubuntu_ami }}"
        region: "{{ aws_region }}"
        security_group: int333-ansible-ec2-sg
        network:
          assign_public_ip: true
        wait: true
        tags:
          Project: INT333-DevOps
      register: ec2_out

    - name: Add new EC2 host to in-memory inventory
      ansible.builtin.add_host:
        hostname: "{{ ec2_out.instances[0].public_ip_address }}"
        groups: aws_web
        ansible_user: ubuntu
        ansible_ssh_private_key_file: "{{ ssh_key_path }}"
        ansible_ssh_common_args: "-o StrictHostKeyChecking=no"

    - name: Wait for SSH port 22 on EC2
      ansible.builtin.wait_for:
        host: "{{ ec2_out.instances[0].public_ip_address }}"
        port: 22
        delay: 15
        timeout: 180

- name: Configure and Deploy Application Role to AWS EC2
  hosts: aws_web
  become: true
  roles:
    - node_webapp
```

### 4. Cleanup Playbook (`cleanup_aws.yml`)

```yaml
---
- name: Terminate INT333 Lab EC2 Instance to Prevent AWS Charges
  hosts: localhost
  connection: local
  gather_facts: false
  tasks:
    - name: Terminate EC2 tagged INT333-Ansible-Web
      amazon.aws.ec2_instance:
        state: absent
        region: "ap-south-1"
        filters:
          "tag:Name": "INT333-Ansible-Web"
          "tag:Project": "INT333-DevOps"
```

Run and verify:

```bash
ansible-playbook deploy_aws.yml
curl -s http://<EC2_PUBLIC_IP>

# Mandatory AWS cleanup after verification!
ansible-playbook cleanup_aws.yml
```

---

## Expected Output

*(Illustrative output)*

```text
PLAY [Provision AWS EC2 Instance for INT333] ***********************************
TASK [Launch t2.micro EC2 instance] ********************************************
changed: [localhost]

PLAY [Configure and Deploy Application Role to AWS EC2] ************************
TASK [node_webapp : Install Nginx web server] **********************************
changed: [<EC2_PUBLIC_IP>]
TASK [node_webapp : Render application HTML] ***********************************
changed: [<EC2_PUBLIC_IP>]
...
$ curl -s http://<EC2_PUBLIC_IP>
<h1>INT333 AWS EC2 Ansible Role App</h1>
```

---

## Result

An Ansible Role using tags, handlers, and `block`/`rescue`/`always` error handling was created and deployed to an AWS EC2 instance, verified over HTTP, and terminated cleanly using `cleanup_aws.yml`.

---

## Common Errors and Solutions

| Error | Cause | Solution |
| :--- | :--- | :--- |
| `Failed to import the required Python library (botocore or boto3)` | Missing AWS SDK in Ansible's Python environment | Install with `pip3 install boto3 botocore` (using the Python shown by `ansible --version`). |
| `Timeout when waiting for <IP>:22` | Security group blocked SSH or wrong public IP CIDR | Verify `<YOUR_PUBLIC_IP>/32` matches your current IP in the Security Group. |
| `Couldn't resolve module amazon.aws.ec2_instance` | Collection not installed | Run `ansible-galaxy collection install amazon.aws`. |
