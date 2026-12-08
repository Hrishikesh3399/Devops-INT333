# Handlers, Tags, and Blocks

## 1. Handlers (`notify` and `handlers`)

**Handlers** are special tasks that only run when **notified** by another task whose state actually changed (`changed: true`). They are ideal for restarting services (`nginx`, `apache2`, `sshd`) only when a config file changes.

- Handlers run **once at the very end of the play**, even if notified by 3 different tasks!
- Use `ansible.builtin.meta: flush_handlers` if you need handlers to run mid-play immediately.
- Use `listen: "restart web"` to trigger multiple handlers from one `notify` name.

```yaml
tasks:
  - name: Update nginx configuration
    ansible.builtin.template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: Restart nginx

handlers:
  - name: Restart nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
```

---

## 2. Tags (`tags`)

**Tags** let you run or skip specific parts of a large playbook without executing everything from scratch.

```yaml
tasks:
  - name: Install packages
    ansible.builtin.apt:
      name: nginx
      state: present
    tags: [install, packages]

  - name: Deploy web config
    ansible.builtin.copy:
      src: index.html
      dest: /var/www/html/index.html
    tags: [config, deploy]
```

### Running with Tags
- Run only `config` tasks: `ansible-playbook site.yml --tags config`
- Skip `install` tasks: `ansible-playbook site.yml --skip-tags install`
- Special built-in tags:
  - `always`: Runs regardless of `--tags` (unless explicitly skipped).
  - `never`: Does NOT run unless explicitly requested via `--tags`.

---

## 3. Blocks (`block`, `rescue`, `always`)

**Blocks** allow you to:
1. Apply shared attributes (`become: true`, `when:`, `tags:`) to a group of tasks at once.
2. Implement **`try / catch / finally`** error handling using `block`, `rescue`, and `always`:
   - `block`: Main tasks to attempt.
   - `rescue`: Runs **only if** a task inside `block` fails (cleanup/rollback/alert).
   - `always`: Runs **no matter what** (whether `block` succeeded or failed).

```yaml
tasks:
  - name: Safe Web App Deployment
    block:
      - name: Download latest app release
        ansible.builtin.get_url:
          url: "http://releases.lab.local/app-v2.tar.gz"
          dest: /tmp/app.tar.gz

      - name: Restart application service
        ansible.builtin.service:
          name: myapp
          state: restarted

    rescue:
      - name: Rollback notice on failure
        ansible.builtin.debug:
          msg: "Deployment failed! Keeping previous version active."

    always:
      - name: Remove temporary archive
        ansible.builtin.file:
          path: /tmp/app.tar.gz
          state: absent
```

---

## Important Exam Points

1. **Handlers** execute only when the notifying task reports `changed`, and run once at the end of the play.
2. **Blocks (`block`/`rescue`/`always`)** work like `try`/`catch`/`finally` for graceful failure recovery and shared `when:` conditions.
3. `--tags` runs only matching tasks; `--skip-tags` excludes matching tasks.
