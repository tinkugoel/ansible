# Ansible 2.20: Module Search - Quick Reference Card

## 🎯 When You Don't Know the Module Name - Quick Solutions

### **The Fastest Way**

```bash
ansible-doc -F <keyword>
```

That's it! This single command is 90% of what you need.

---

## Quick Search Examples

### Searching for Common Tasks

```bash
# Copy files
ansible-doc -F copy
Result → ansible.builtin.copy

# Install packages
ansible-doc -F package
Result → ansible.builtin.apt, yum, pip, etc.

# Manage users
ansible-doc -F user
Result → ansible.builtin.user

# Manage services
ansible-doc -F service
Result → ansible.builtin.service, systemd

# Edit files
ansible-doc -F lineinfile
Result → ansible.builtin.lineinfile

# Run commands
ansible-doc -F command
Result → ansible.builtin.command, shell, script

# Get files from remote
ansible-doc -F fetch
Result → ansible.builtin.fetch

# Template files
ansible-doc -F template
Result → ansible.builtin.template
```

---

## Alternative Methods If First Doesn't Work

### Method 1: List All and Filter
```bash
ansible-doc -l | grep keyword
```

### Method 2: Case-Insensitive Search
```bash
ansible-doc -l | grep -i KEYWORD
```

### Method 3: Multiple Keywords
```bash
ansible-doc -l | grep word1 | grep word2
```

### Method 4: Collection-Specific
```bash
ansible-doc -l | grep "^community.general"
```

---

## Decision Trees for Common Scenarios

### "I need to copy/transfer files"

```
Copy FILES TO remote?
  ├─ YES → copy module
  │   Command: ansible-doc copy
  │
Copy FILES FROM remote?
  ├─ YES → fetch module
  │   Command: ansible-doc fetch
  │
Sync DIRECTORIES?
  ├─ YES → synchronize module
  │   Command: ansible-doc synchronize
```

### "I need to manage packages"

```
What OS?
├─ Debian/Ubuntu (apt-based) → ansible-doc apt
├─ RedHat/CentOS 7 (yum) → ansible-doc yum
├─ RedHat/CentOS 8+ (dnf) → ansible-doc dnf
├─ Python packages → ansible-doc pip
├─ Arch Linux → ansible-doc -l | grep pacman
└─ SUSE → ansible-doc -l | grep zypper
```

### "I need to manage users/groups"

```
What do you need?
├─ Create/modify/delete users → ansible-doc user
├─ Create/modify/delete groups → ansible-doc group
├─ Grant sudo access → ansible-doc -l | grep sudoers
└─ Manage SSH keys → ansible-doc -l | grep authorized_key
```

### "I need to manage services"

```
What system?
├─ Modern Linux (systemd) → ansible-doc systemd
├─ Older systems (sysvinit) → ansible-doc service
└─ Windows → ansible-doc -l | grep win_service
```

### "I need to execute commands"

```
How complex?
├─ Simple command (no pipes/redirects)
│   → ansible-doc command
├─ With pipes, redirects, variables
│   → ansible-doc shell
├─ From script file
│   → ansible-doc script
└─ Low-level/bootstrap
   → ansible-doc raw
```

### "I need to manage configuration files"

```
File format?
├─ INI format → ansible-doc -l | grep ini_file
├─ JSON format → ansible-doc -l | grep json
├─ XML format → ansible-doc -l | grep xml
├─ YAML format → ansible-doc -l | grep yaml
├─ Using template → ansible-doc template
├─ Editing specific lines → ansible-doc lineinfile
└─ Complete replacement → ansible-doc copy
```

---

## One-Command Reference

| Need | Command | Module |
|------|---------|--------|
| Copy files | `ansible-doc -F copy` | copy |
| Install packages | `ansible-doc -F package` | apt/yum/pip |
| Manage users | `ansible-doc -F user` | user |
| Manage groups | `ansible-doc -F group` | group |
| Start services | `ansible-doc -F service` | systemd/service |
| Edit files | `ansible-doc -F lineinfile` | lineinfile |
| Template files | `ansible-doc -F template` | template |
| Run commands | `ansible-doc -F command` | shell/command |
| Get remote files | `ansible-doc -F fetch` | fetch |
| AWS operations | `ansible-doc -l \| grep aws` | amazon.aws.* |
| Database ops | `ansible-doc -F database` | mysql_db/postgresql |
| Docker | `ansible-doc -l \| grep docker` | community.docker.* |
| Kubernetes | `ansible-doc -l \| grep kubernetes` | community.kubernetes.* |

---

## Next Steps After Finding Module

```bash
# 1. Confirm it's what you need
ansible-doc module_name

# 2. Get YAML template
ansible-doc -s module_name

# 3. Copy-paste template into playbook
# 4. Modify parameters
# 5. Done!
```

---

## If You're Still Stuck

### Broader Searches

```bash
# See all modules in a category
ansible-doc -l | head -50

# See what collections you have
ansible-galaxy collection list

# See what modules are available
ansible-doc -l | wc -l  # How many total?
```

### Install Missing Collection

```bash
# General utilities
ansible-galaxy collection install community.general

# AWS operations
ansible-galaxy collection install amazon.aws

# Azure operations
ansible-galaxy collection install azure.azcollection

# Docker operations
ansible-galaxy collection install community.docker

# Kubernetes operations
ansible-galaxy collection install community.kubernetes
```

---

## Useful Aliases to Add to ~/.bashrc

```bash
# Module searching
alias adoc='ansible-doc'
alias adoc-list='ansible-doc -l'
alias adoc-search='ansible-doc -F'
alias adoc-snippet='ansible-doc -s'
alias adoc-json='ansible-doc -j'

# Common modules
alias adoc-copy='ansible-doc -s copy'
alias adoc-apt='ansible-doc -s apt'
alias adoc-user='ansible-doc -s user'
alias adoc-service='ansible-doc -s systemd'
alias adoc-shell='ansible-doc -s shell'
alias adoc-template='ansible-doc -s template'

# After adding, reload:
source ~/.bashrc
```

Then use:
```bash
adoc-search copy        # Search for copy module
adoc-snippet file       # Get file module snippet
adoc-json service       # Get JSON format
```

---

## Real-World Examples

### Example 1: Unknown module name for installing nginx

```bash
$ ansible-doc -F package
# Find: ansible.builtin.apt (for Ubuntu)

$ ansible-doc apt
# Understand the module

$ ansible-doc -s apt
# Get template to use
```

### Example 2: Multiple ways to do same thing

```bash
$ ansible-doc -l | grep "service\|systemd"
# Shows both options

$ ansible-doc systemd
$ ansible-doc service
# Compare them, choose best one
```

### Example 3: AWS operation without knowing exact module

```bash
$ ansible-doc -l | grep aws | head -10
# List AWS modules

$ ansible-doc amazon.aws.ec2_instance
# View specific one
```

---

## Troubleshooting

### "Module not found"

```bash
# Check if it's available in 2.20
ansible --version  # Verify version

# Check if collection is installed
ansible-galaxy collection list

# Install collection
ansible-galaxy collection install community.general
```

### "Too many results"

```bash
# Add more keywords
ansible-doc -l | grep "word1" | grep "word2"

# Or limit to collection
ansible-doc -l | grep "^community.general"
```

### "Can't find what I'm looking for"

```bash
# Browse all
ansible-doc -l | less

# Describe what you need
ansible-doc -l | grep -i "what you want"

# Check collections
ansible-galaxy collection list
```

---

## 80/20 Rule for Ansible Module Searching

**80% of the time, you need these:**

```bash
# Copy files
ansible-doc copy

# Install packages  
ansible-doc apt
ansible-doc yum

# Manage users
ansible-doc user

# Manage services
ansible-doc systemd

# Edit files
ansible-doc lineinfile

# Run commands
ansible-doc shell

# Template files
ansible-doc template
```

**20% of the time, you need:**
- Cloud modules (AWS, Azure, GCP)
- Database modules
- Network modules
- Container modules (Docker, Kubernetes)

---

## For Deep Dives

```bash
# View full documentation
ansible-doc module_name

# Get JSON for parsing/scripting
ansible-doc -j module_name

# See examples in docs
ansible-doc module_name | grep -A 20 "EXAMPLES"

# Check return values
ansible-doc module_name | grep -A 20 "RETURN"
```

---

## Remember This!

### Primary Command (Use This 90% of Time):
```bash
ansible-doc -F <keyword>
```

### Fallback Command (When above doesn't work):
```bash
ansible-doc -l | grep -i <keyword>
```

### Once You Find It:
```bash
ansible-doc -s <module_name>  # Get template
```

---

## Top 10 Modules You'll Use Most

1. **copy** - Copy files to remote
2. **apt** - Install packages (Ubuntu/Debian)
3. **yum** - Install packages (RHEL/CentOS)
4. **user** - Manage user accounts
5. **service/systemd** - Manage services
6. **file** - Manage file properties
7. **template** - Create files from templates
8. **shell** - Execute shell commands
9. **lineinfile** - Edit specific file lines
10. **command** - Execute simple commands

Master these first! 🚀

---

## Quick Cheat Sheet

```
SEARCH:          ansible-doc -F word
LIST:            ansible-doc -l
VIEW:            ansible-doc module
SNIPPET:         ansible-doc -s module
JSON:            ansible-doc -j module
FILTER TYPE:     ansible-doc -l -t filter
TEST TYPE:       ansible-doc -l -t test
COLLECTION:      ansible-doc -l | grep "^collection"
CASE-SENSITIVE:  ansible-doc -l | grep word
CASE-INSENSITIVE:ansible-doc -l | grep -i WORD
```

---

## Last Tip

If you remember NOTHING else, remember this:

```bash
ansible-doc -F <what_you_need>
```

This single command will solve 90% of "I don't know the module name" problems!

---

**Happy Ansible-ing! 🎯**
