# Ansible Handlers: Quick Reference Card

## What Are Handlers? (30-Second Explanation)

```
Handlers = Tasks that run ONLY when something changes

├─ Regular Task: Runs every time
└─ Handler: Runs ONLY if a task changes AND notifies it

Key: changed=true + notify = handler runs
```

---

## Handler Lifecycle

```
TASK RUNS
  ↓
CHANGED? (changed=true)
  ├─ YES → notify handler (add to queue)
  └─ NO → skip notification
  ↓
ALL TASKS COMPLETE
  ↓
EXECUTE QUEUED HANDLERS
  (in definition order, once each)
  ↓
PLAYBOOK ENDS
```

---

## Handler Syntax (All Variations)

### Basic Definition

```yaml
handlers:
  - name: handler_name
    module_name:
      param: value
      
# Example:
handlers:
  - name: restart nginx
    service:
      name: nginx
      state: restarted
```

### With Options

```yaml
handlers:
  - name: my handler
    service:
      name: nginx
      state: restarted
    listen: "alternative name"        # Alternative notify method
    become: yes                        # Run as sudo
    when: condition                    # Run only if condition true
    ignore_errors: yes                 # Continue if fails
    vars:                              # Handler-specific variables
      var1: value1
```

---

## How to Call Handlers (4 Methods)

### Method 1: Single Handler (Most Common)

```yaml
tasks:
  - name: Task name
    module_name:
      param: value
    notify: handler_name              # Call single handler
```

**Example:**
```yaml
tasks:
  - name: Copy nginx config
    copy:
      src: nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: restart nginx

handlers:
  - name: restart nginx
    service:
      name: nginx
      state: restarted
```

---

### Method 2: Multiple Handlers (List)

```yaml
tasks:
  - name: Task name
    module_name:
      param: value
    notify:                           # Call multiple handlers
      - handler_name1
      - handler_name2
      - handler_name3
```

**Example:**
```yaml
tasks:
  - name: Update all configs
    copy:
      src: configs/
      dest: /etc/app/
    notify:
      - reload security
      - restart app
      - update firewall

handlers:
  - name: reload security
    command: /usr/bin/reload-selinux
  
  - name: restart app
    service:
      name: myapp
      state: restarted
  
  - name: update firewall
    command: /usr/sbin/ufw reload
```

---

### Method 3: Using `listen` (Event-Based)

```yaml
handlers:
  - name: handler1
    service:
      name: nginx
      state: restarted
    listen: "restart web services"    # Listen to event name
  
  - name: handler2
    service:
      name: apache
      state: restarted
    listen: "restart web services"    # Same event!

tasks:
  - name: Update configs
    copy:
      src: configs/
      dest: /etc/
    notify: restart web services      # Triggers both handlers!
```

**When to Use:**
- Multiple handlers for same event
- Want to group related handlers
- Handler names are complex or long

---

### Method 4: Force Immediate Execution

```yaml
tasks:
  - name: Update config
    copy:
      src: config
      dest: /etc/app/config
    notify: restart app
  
  - name: FORCE HANDLERS NOW
    meta: flush_handlers             # Run handlers immediately!
    # All queued handlers run here, not at end!
  
  - name: Task after handlers
    debug:
      msg: "Handlers already executed"

handlers:
  - name: restart app
    service:
      name: app
      state: restarted
```

**When to Use:**
- Next task needs changes to take effect
- Must verify after restart
- Can't wait until end of play

---

## Calling Multiple Handlers

### From Single Task

```yaml
tasks:
  - name: Update configs
    copy:
      src: app.conf
      dest: /etc/app/app.conf
    notify:
      - validate config
      - restart app
      - reload balancer
      - update monitoring

handlers:
  - name: validate config
    command: /usr/bin/validate
  
  - name: restart app
    service:
      name: app
      state: restarted
  
  - name: reload balancer
    command: /usr/bin/reload-lb
  
  - name: update monitoring
    command: /usr/bin/update-monitoring
```

**Execution:**
```
If task changes:
├─ Notify all 4 handlers
└─ After tasks:
   ├─ validate config (first defined)
   ├─ restart app (second defined)
   ├─ reload balancer (third defined)
   └─ update monitoring (fourth defined)
```

---

### From Multiple Tasks (Deduplication)

```yaml
tasks:
  - name: Update nginx.conf
    copy:
      src: nginx.conf
      dest: /etc/nginx/nginx.conf
    notify: restart nginx        # Notify handler

  - name: Update ssl.conf
    copy:
      src: ssl.conf
      dest: /etc/nginx/ssl.conf
    notify: restart nginx        # Same handler!

  - name: Update security.conf
    copy:
      src: security.conf
      dest: /etc/nginx/security.conf
    notify: restart nginx        # Same handler!

handlers:
  - name: restart nginx
    service:
      name: nginx
      state: restarted
```

**Execution:**
```
Task 1 changes → Notify restart nginx (queue: [restart nginx])
Task 2 changes → Notify restart nginx (already in queue)
Task 3 changes → Notify restart nginx (already in queue)

Handlers:
  restart nginx → RUNS ONCE (deduplication!)
```

**Result:** nginx restarted 1 time, not 3 times! ✓

---

## With Task Change vs Without Task Change

### Scenario 1: Task WITH Change (Handler Runs)

```yaml
tasks:
  - name: Copy config
    copy:
      src: new.conf
      dest: /etc/app/app.conf
    notify: restart app
    # File is different → changed=true
    # notify is triggered!

handlers:
  - name: restart app
    service:
      name: app
      state: restarted
    # This WILL RUN
```

**Result:**
```
Config updated ✓
Handler notified ✓
Handler executed ✓
App restarted ✓
```

---

### Scenario 2: Task WITHOUT Change (Handler Skipped)

```yaml
tasks:
  - name: Copy config
    copy:
      src: new.conf
      dest: /etc/app/app.conf
    notify: restart app
    # File already correct → changed=false
    # notify is NOT triggered!

handlers:
  - name: restart app
    service:
      name: app
      state: restarted
    # This WILL NOT RUN
```

**Result:**
```
Config correct ✓ (no change)
Handler NOT notified
Handler NOT executed
App NOT restarted (good! unnecessary restart avoided!)
```

---

### Scenario 3: Task SKIPPED (Handler Not Run)

```yaml
tasks:
  - name: Copy config (conditional)
    copy:
      src: new.conf
      dest: /etc/app/app.conf
    notify: restart app
    when: update_enabled  # Task skipped!
    # Task never runs → handler never notified!

handlers:
  - name: restart app
    service:
      name: app
      state: restarted
    # This WILL NOT RUN
```

**Result:**
```
Task skipped (when: false)
Handler not notified
Handler not executed
```

---

### Scenario 4: Task FAILED (Handler Not Run)

```yaml
tasks:
  - name: Copy config
    copy:
      src: nonexistent.conf      # File doesn't exist!
      dest: /etc/app/app.conf
    notify: restart app
    # Task fails → handler never runs!

handlers:
  - name: restart app
    service:
      name: app
      state: restarted
    # This WILL NOT RUN
```

**Result:**
```
Task failed ✗
Handler not notified
Handler not executed
Config not updated (good! app not restarted with bad config!)
```

---

## Handler Behavior (Defaults)

### When Handlers Run
```
Handlers run AFTER all tasks in the play complete
(unless you use meta: flush_handlers)
```

### Handler Order
```
Handlers run in DEFINITION order
(not notification order!)
```

### Deduplication
```
Same handler notified multiple times
= Runs ONCE (deduplicated!)
```

### Per-Host Execution
```
Each host has its own handler queue
Handlers don't cross hosts
```

---

## Common Patterns

### Pattern 1: Update and Restart

```yaml
---
- hosts: webservers
  tasks:
    - name: Update nginx config
      copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
      notify: restart nginx
      # Only restart if config changed!

  handlers:
    - name: restart nginx
      service:
        name: nginx
        state: restarted
```

---

### Pattern 2: Multiple Configs, One Restart

```yaml
---
- hosts: webservers
  tasks:
    - name: Update nginx.conf
      copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
      notify: restart nginx

    - name: Update ssl.conf
      copy:
        src: ssl.conf
        dest: /etc/nginx/ssl.conf
      notify: restart nginx
      # Same handler (runs once!)

    - name: Update modules.conf
      copy:
        src: modules.conf
        dest: /etc/nginx/modules.conf
      notify: restart nginx
      # Same handler (still runs once!)

  handlers:
    - name: restart nginx
      service:
        name: nginx
        state: restarted
```

---

### Pattern 3: Multiple Handlers with Listen

```yaml
---
- hosts: servers
  tasks:
    - name: Update all configs
      copy:
        src: config/
        dest: /etc/
      notify: restart all services

  handlers:
    - name: restart nginx
      service:
        name: nginx
        state: restarted
      listen: restart all services

    - name: restart php
      service:
        name: php-fpm
        state: restarted
      listen: restart all services

    - name: restart mysql
      service:
        name: mysql
        state: restarted
      listen: restart all services
    # All 3 run when notified!
```

---

### Pattern 4: Validate Then Restart

```yaml
---
- hosts: servers
  tasks:
    - name: Update config
      copy:
        src: app.conf
        dest: /etc/app/app.conf
      notify:
        - validate config
        - restart app

  handlers:
    - name: validate config
      command: /usr/bin/app-validate
      # Runs first (defined first)

    - name: restart app
      service:
        name: app
        state: restarted
      # Runs second (defined second)
```

---

## Decision Trees

### When to Use Handlers?

```
Task changes something important?
  ├─ Service needs restart? → YES, use handler!
  ├─ Config needs reload? → YES, use handler!
  ├─ Notification needed? → YES, use handler!
  └─ Any reaction needed? → YES, use handler!

For simple tasks:
  └─ Just run the task, no handler needed
```

---

### How to Call Handler?

```
One handler?
  └─ notify: handler_name

Multiple handlers?
  ├─ If list: notify: [h1, h2, h3]
  └─ If grouped: notify: restart all services (with listen)

Need immediate execution?
  └─ meta: flush_handlers

Let default execution run?
  └─ Task ends, handlers run after all tasks
```

---

## Quick Commands

```bash
# Run playbook
ansible-playbook playbook.yml

# Verbose (see notifications)
ansible-playbook playbook.yml -v

# Very verbose (see handler details)
ansible-playbook playbook.yml -vv

# Dry run
ansible-playbook playbook.yml --check

# Check syntax only
ansible-playbook playbook.yml --syntax-check
```

---

## Common Mistakes & Fixes

| Mistake | Fix |
|---------|-----|
| notify name ≠ handler name | Make names match exactly! |
| Handler runs always | Make sure task actually changes |
| Handler doesn't run | Check if task changed |
| Service restarts multiple times | Use deduplication (same handler name) |
| Wrong handler order | Reorder handler definitions |
| Typo in handler name | Check spelling exactly |

---

## Comparison Table

```
┌──────────────┬──────────────┬──────────────────┐
│ Task Result  │ notify?      │ Handler Runs?    │
├──────────────┼──────────────┼──────────────────┤
│ changed=true │ YES          │ YES ✓            │
│ changed=false│ NO           │ NO ✗             │
│ SKIPPED      │ NO           │ NO ✗             │
│ FAILED       │ NO           │ NO ✗             │
└──────────────┴──────────────┴──────────────────┘

RULE:
Handler runs ONLY if:
1. Task result = changed=true
2. Task has "notify"
3. Task completed (not failed/skipped)
```

---

## Handler vs Task

```
REGULAR TASK:
├─ Runs every time
├─ Always executed
└─ For actual work

HANDLER:
├─ Runs only if notified
├─ Runs only if changed
└─ For reactions to changes
```

---

## Best Practices Checklist

- [ ] Use descriptive handler names
- [ ] Make notify name match handler name exactly
- [ ] Use deduplication (multiple notifies, same handler)
- [ ] Keep handlers at play level
- [ ] Define handlers in logical order
- [ ] Use "when" for conditional handlers
- [ ] Validate before restarting (when needed)
- [ ] Use meta: flush_handlers only when necessary

---

## Example: Complete Playbook with Handlers

```yaml
---
- hosts: webservers
  become: yes
  
  tasks:
    # Update nginx package
    - name: Install/update nginx
      apt:
        name: nginx
        state: latest
      notify: restart nginx

    # Update nginx config
    - name: Copy nginx config
      copy:
        src: nginx.conf
        dest: /etc/nginx/nginx.conf
        backup: yes
      notify:
        - validate nginx
        - restart nginx

    # Update SSL cert
    - name: Copy SSL certificate
      copy:
        src: ssl.crt
        dest: /etc/ssl/certs/server.crt
      notify: restart nginx

    # Enable nginx
    - name: Ensure nginx is enabled
      systemd:
        name: nginx
        enabled: yes

  handlers:
    - name: validate nginx
      command: nginx -t
      register: nginx_check

    - name: restart nginx
      service:
        name: nginx
        state: restarted
      when: nginx_check.rc == 0
      # Only restart if validation passed
```

---

## Execution Example

```
Running playbook...

TASK: Install/update nginx
  Result: changed ✓
  Notify: restart nginx

TASK: Copy nginx config
  Result: changed ✓
  Notify: validate nginx, restart nginx

TASK: Copy SSL certificate
  Result: ok (no change)
  Notify: NOT triggered

TASK: Ensure nginx is enabled
  Result: ok (no change)

ALL TASKS COMPLETE ✓

HANDLERS:
  validate nginx → OK ✓
  restart nginx → restarted ✓

PLAYBOOK COMPLETED ✓
```

---

## Key Concepts

### 1. Notify vs When
```yaml
# ❌ Long way (old style):
- copy: src=file dest=/tmp/file
  register: file_changed

- service: name=nginx state=restarted
  when: file_changed is changed

# ✓ Clean way (use handlers):
- copy: src=file dest=/tmp/file
  notify: restart nginx

handlers:
  - name: restart nginx
    service: name=nginx state=restarted
```

### 2. Deduplication
```yaml
# Multiple notifies, ONE run:
notify: restart app (task 1)
notify: restart app (task 2)
notify: restart app (task 3)

Result: Handler runs ONCE, not three times!
```

### 3. Definition Order
```yaml
# Handlers run in definition order:
handlers:
  - name: handler A  # Runs FIRST
  - name: handler B  # Runs SECOND
  - name: handler C  # Runs THIRD

# Not in notification order!
```

---

## Troubleshooting Checklist

- [ ] Handler name matches notify name exactly?
- [ ] Handler is defined in handlers section?
- [ ] Task actually changes something (changed=true)?
- [ ] Task didn't skip or fail?
- [ ] Running full playbook (not with --tags)?
- [ ] Correct indentation in YAML?
- [ ] Handler module parameters correct?

---

## Quick Reference Syntax

```yaml
# Define handler
handlers:
  - name: my_handler
    service:
      name: app
      state: restarted

# Notify handler
tasks:
  - name: task
    copy:
      src: file
      dest: /tmp/file
    notify: my_handler

# Multiple handlers
notify:
  - handler1
  - handler2
  - handler3

# Listen syntax
listen: "event name"
notify: "event name"

# Flush handlers (immediate)
- meta: flush_handlers
```

---

**Print this card and keep at desk! 📋**

All scenarios, methods, and quick reference in one place!
