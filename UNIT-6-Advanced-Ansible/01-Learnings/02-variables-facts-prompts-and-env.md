# Variables, Facts, Prompts, and Environment Variables

## 1. Ansible Variables

Variables let you reuse playbooks across environments without hardcoding ports, usernames, or paths. Referenced using Jinja2 double braces: `"{{ var_name }}"`.

### Where Variables Can Be Defined (Low -> High Precedence)
1. Role `defaults/main.yml` (lowest — easiest to override)
2. Inventory `group_vars/<group>.yml` and `host_vars/<host>.yml`
3. Playbook `vars:` or `vars_files:`
4. Role `vars/main.yml`
5. Task-level `vars:` and `register:`
6. Command-line `-e "key=value"` (`--extra-vars` — highest precedence!)

```yaml
- name: Variable Example
  hosts: webservers
  vars:
    app_name: int333-portal
    app_port: 8080
  vars_files:
    - vars/common.yml
  tasks:
    - name: Print app details
      ansible.builtin.debug:
        msg: "Deploying {{ app_name }} on port {{ app_port }}"
```

---

## 2. Ansible Facts (`ansible_facts`)

At the start of every play, Ansible runs the `setup` module automatically (`gather_facts: true`) and stores target machine info in `ansible_facts`:

- `ansible_facts['os_family']` (or `ansible_os_family`): `"Debian"`, `"RedHat"`
- `ansible_facts['distribution']`: `"Ubuntu"`, `"CentOS"`
- `ansible_facts['default_ipv4']['address']`: Primary IPv4 address
- `ansible_facts['processor_vcpus']`: CPU core count

### Custom Facts
Place static `.fact` (INI or JSON) files inside `/etc/ansible/facts.d/` on Managed Nodes; Ansible reads them under `ansible_facts['ansible_local']`.

---

## 3. Interactive Prompts (`vars_prompt`)

Use `vars_prompt` when a playbook needs interactive user input at runtime (such as environment name, release version, or a temporary password with `private: true`):

```yaml
- name: Interactive Deployment Playbook
  hosts: webservers
  become: true

  vars_prompt:
    - name: deploy_env
      prompt: "Enter target environment (dev/staging/prod)"
      private: false
      default: "dev"

    - name: app_secret_token
      prompt: "Enter runtime secret token"
      private: true

  tasks:
    - name: Show chosen environment
      ansible.builtin.debug:
        msg: "Target environment is {{ deploy_env }}"
```

---

## 4. Environment Variables

Two ways to work with environment variables in Ansible:

### A. Setting Remote Environment Variables for a Task (`environment:` keyword)
Useful when a command or package install needs `HTTP_PROXY`, `PATH`, or `NODE_ENV`:
```yaml
- name: Install Node dependencies behind proxy
  ansible.builtin.command: npm install
  args:
    chdir: /opt/webapp
  environment:
    NODE_ENV: production
    HTTP_PROXY: "http://proxy.lab.local:3128"
```
*(You can also set `environment:` at the play level to apply to all tasks in that play.)*

### B. Reading Control Node Environment Variables (`lookup('env', ...)`)
```yaml
- name: Read AWS region from Control Node environment
  ansible.builtin.debug:
    msg: "Using region {{ lookup('env', 'AWS_DEFAULT_REGION') | default('ap-south-1', true) }}"
```

---

## Important Exam Points

1. Extra variables passed on the CLI (`-e` / `--extra-vars`) have the **highest variable precedence** in Ansible.
2. `gather_facts: false` skips fact collection to speed up playbooks when OS facts aren't needed.
3. `environment:` sets environment variables on the **remote target** for a task/play, whereas `lookup('env', 'VAR')` reads an environment variable from the **Control Node**.
