# INT333 – DevOps (Academic Year 2026–27)

Complete B.Tech CSE study notes, command references, installation guides, and lab practicals for **INT333 – DevOps**.

This repository is organized unit-by-unit to help with:
- Semester lectures and quick topic revision
- University theory exams and viva preparation
- Hands-on lab practicals on Ubuntu Linux (with CentOS/RHEL equivalents)

---

## Unit-Wise Table of Contents

| Unit | Topic | Directory |
| :--- | :--- | :--- |
| Unit 1 | Puppet Basics | [UNIT-1-Puppet-Basics](./UNIT-1-Puppet-Basics/README.md) |
| Unit 2 | Advanced Puppet | [UNIT-2-Advanced-Puppet](./UNIT-2-Advanced-Puppet/README.md) |
| Unit 3 | Nagios Monitoring | [UNIT-3-Nagios-Monitoring](./UNIT-3-Nagios-Monitoring/README.md) |
| Unit 4 | Infrastructure as Code with Terraform | [UNIT-4-Terraform-IaC](./UNIT-4-Terraform-IaC/README.md) |
| Unit 5 | Introduction to Ansible | [UNIT-5-Ansible-Basics](./UNIT-5-Ansible-Basics/README.md) |
| Unit 6 | Advanced Ansible | [UNIT-6-Advanced-Ansible](./UNIT-6-Advanced-Ansible/README.md) |

---

## Technologies Covered

- **Configuration Management (Pull Model):** Puppet, Facter, EPP/ERB Templates, Puppet Server & CA
- **Continuous Monitoring:** Nagios Core, Nagios Plugins (Bash & Python), Apache/Nginx Monitoring
- **Infrastructure as Code (IaC):** Terraform, HCL, Multi-Cloud (AWS, Azure, GCP), State & Modules
- **Configuration Management (Push Model):** Ansible, YAML Playbooks, Roles, Handlers, Vault, AWS EC2
- **Lab Virtualization:** VirtualBox, Vagrant, Ubuntu Linux, CentOS / RHEL

---

## Repository Structure

```text
INT 333 - DevOps/
├── README.md
├── references.md
├── UNIT-1-Puppet-Basics/
│   ├── README.md
│   ├── 01-Learnings/
│   ├── 02-Commands/
│   ├── 03-Practicals/
│   └── 04-Installation/
├── UNIT-2-Advanced-Puppet/
│   ├── README.md
│   ├── 01-Learnings/
│   ├── 02-Commands/
│   └── 03-Practicals/
├── UNIT-3-Nagios-Monitoring/
│   ├── README.md
│   ├── 01-Learnings/
│   ├── 02-Commands/
│   ├── 03-Practicals/
│   └── 04-Installation/
├── UNIT-4-Terraform-IaC/
│   ├── README.md
│   ├── 01-Learnings/
│   ├── 02-Commands/
│   ├── 03-Practicals/
│   └── 04-Installation/
├── UNIT-5-Ansible-Basics/
│   ├── README.md
│   ├── 01-Learnings/
│   ├── 02-Commands/
│   ├── 03-Practicals/
│   └── 04-Installation/
└── UNIT-6-Advanced-Ansible/
    ├── README.md
    ├── 01-Learnings/
    ├── 02-Commands/
    └── 03-Practicals/
```

> **Note:** `04-Installation/` is included only in units where tool installation/setup is part of the syllabus (Units 1, 3, 4, and 5). Units 2 and 6 build directly on the setups from Units 1 and 5.

---

## How to Use These Notes

1. **Before Lab / Practicals:** Start with `04-Installation/` (or the previous unit's setup) and then follow `03-Practicals/`.
2. **For Concept Clarity:** Read the topic files inside `01-Learnings/` in numerical order. Each file ends with quick exam/viva points.
3. **For Quick Lookup:** Use `02-Commands/` as a cheat sheet for syntax, flags, and illustrative sample outputs.
4. **Safety Note:** All IP addresses, usernames, passwords, AWS keys, and SSH `.pem` paths in these notes are placeholders (such as `<EC2_PUBLIC_IP>` or `/path/to/key.pem`). Never commit real credentials or `.tfstate` files to GitHub.

---

## References

See [references.md](./references.md) for official documentation links and learning resources.
