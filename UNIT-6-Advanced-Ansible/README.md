# Unit 6: Advanced Ansible

This unit covers writing structured YAML playbooks, running `ansible-playbook` CLI options, variables, facts, interactive prompts, environment variables, handlers, tags, error-handling blocks, reusable Ansible Roles, deploying applications on AWS EC2, and end-to-end Terraform + Ansible automation.

> **Installation Note:** Ansible installation and basic inventory setup are covered in [Unit 5 Installation Guide](../UNIT-5-Ansible-Basics/04-Installation/ansible-installation-guide.md).

## Topics Covered

- Playbooks and Their Structure (YAML, Plays, Tasks, Modules)
- Writing & Running Playbooks using `ansible-playbook` & CLI Flags
- Real-World Playbook Examples
- Variables, Facts, Interactive Prompts (`vars_prompt`), and Environment Variables
- Handlers (`notify` / `listen`), Tags, and Error-Handling Blocks (`block` / `rescue` / `always`)
- Ansible Roles (`ansible-galaxy init` layout)
- Ansible with AWS EC2 for Application Deployment (`amazon.aws` & Dynamic Inventory)
- End-to-End Terraform and Ansible Automation

## Folder Contents

- **Learnings:** [01-Learnings](./01-Learnings/)
  - [01-playbooks-structure-and-cli.md](./01-Learnings/01-playbooks-structure-and-cli.md)
  - [02-variables-facts-prompts-and-env.md](./01-Learnings/02-variables-facts-prompts-and-env.md)
  - [03-handlers-tags-and-blocks.md](./01-Learnings/03-handlers-tags-and-blocks.md)
  - [04-ansible-roles-and-aws-deployment.md](./01-Learnings/04-ansible-roles-and-aws-deployment.md)
- **Commands:** [02-Commands](./02-Commands/)
  - [advanced-ansible-commands.md](./02-Commands/advanced-ansible-commands.md)
- **Practicals:** [03-Practicals](./03-Practicals/)
  - [practical-01-playbooks-packages-and-services.md](./03-Practicals/practical-01-playbooks-packages-and-services.md)
  - [practical-02-roles-tags-blocks-and-aws-ec2.md](./03-Practicals/practical-02-roles-tags-blocks-and-aws-ec2.md)
  - [practical-03-terraform-ansible-pipeline.md](./03-Practicals/practical-03-terraform-ansible-pipeline.md)
