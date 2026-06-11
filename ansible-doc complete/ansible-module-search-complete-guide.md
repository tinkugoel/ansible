# Ansible 2.20: Complete Guide to Search for Modules When Exact Name is Unknown

## Table of Contents
1. [Quick Search Methods](#quick-search-methods)
2. [Search by Functionality](#search-by-functionality)
3. [Advanced Search Techniques](#advanced-search-techniques)
4. [Practical Examples](#practical-examples)
5. [Search by Collection](#search-by-collection)
6. [Troubleshooting Search Issues](#troubleshooting-search-issues)
7. [Interactive Search Methods](#interactive-search-methods)

---

## Quick Search Methods

### Method 1: Using `-F` (Search) Flag - MOST DIRECT WAY ⭐

The `-F` or `--search` flag is the primary method to search for modules when you don't know the exact name:

```bash
# Basic search syntax
ansible-doc -F <keyword>

# Example: Search for modules related to "file"
ansible-doc -F file

# Output example:
# ansible.builtin.copy
# ansible.builtin.fetch
# ansible.builtin.file
# ansible.builtin.lineinfile
# ansible.builtin.synchronize
# ansible.builtin.template
# community.general.file_tree
# community.general.ini_file
# community.general.xml
```

**Why this is best:**
- Searches module names AND descriptions
- Case-sensitive by default
- Returns relevant results
- Fastest for quick lookups

---

### Method 2: List All Modules Then Filter with grep

```bash
# List all modules and search within them
ansible-doc -l | grep <keyword>

# Example: Find all user-related modules
ansible-doc -l | grep user

# Output:
# ansible.builtin.user                           Manage user accounts
# ansible.builtin.user_facts                     Gather user information
# community.general.xfails_user                  User fail override
# community.general.sudoers_user                 Sudo configuration
```

**Advantages:**
- Flexible - can see full output
- Easy to pipe to other commands
- Can combine multiple filters

---

### Method 3: Case-Insensitive Search

```bash
# Case-insensitive search with grep
ansible-doc -l | grep -i package

# This will find:
# ansible.builtin.apt        (contains "package" in description)
# ansible.builtin.yum        (package management)
# ansible.builtin.pip        (package management)

# Also case-insensitive with ansible-doc
ansible-doc -l | grep -i "USER\|ACCOUNT"
```

**When to use:**
- When you're unsure about capitalization
- When searching descriptions
- For broader searches

---

## Search by Functionality

### Category 1: File Management Modules

```bash
# Find all file-related modules
ansible-doc -F file

# Output includes:
# ansible.builtin.copy       Copy files to remote locations
# ansible.builtin.fetch      Fetch files from remote nodes
# ansible.builtin.file       Manage files and file properties
# ansible.builtin.lineinfile Manage lines in text files
# ansible.builtin.synchronize Synchronize files between systems
# ansible.builtin.template   Template a file out to a remote server
```

**Decision tree for file operations:**

```
Do you need to:
├─ Copy a file to remote? → use: copy
├─ Get a file from remote? → use: fetch
├─ Manage permissions/ownership? → use: file
├─ Sync directory contents? → use: synchronize
├─ Edit specific lines? → use: lineinfile
├─ Create from template? → use: template
└─ Work with special formats?
   ├─ INI files → community.general.ini_file
   ├─ JSON files → community.general.json
   ├─ XML files → community.general.xml
   └─ YAML files → community.general.yaml
```

### Category 2: Package Management Modules

```bash
# Find package managers
ansible-doc -F package

# Output includes:
# ansible.builtin.apt       Debian/Ubuntu package management
# ansible.builtin.yum       RedHat/CentOS package management
# ansible.builtin.dnf       DNF package management (RHEL 8+)
# ansible.builtin.pip       Python package management
# ansible.builtin.pkg5      Solaris package management
# community.general.pacman  Arch Linux package management
# community.general.zypper  SUSE package management
```

**Decision tree for package installation:**

```
What OS are you targeting?
├─ Debian/Ubuntu (apt) → apt module
├─ RHEL 7/CentOS 7 (yum) → yum module
├─ RHEL 8+ / CentOS 8+ (dnf) → dnf module
├─ Arch Linux → community.general.pacman
├─ SUSE/openSUSE → community.general.zypper
└─ Python packages → pip module
```

### Category 3: User and Group Management

```bash
# Find user management modules
ansible-doc -F user

# Output:
# ansible.builtin.group              Manage UNIX groups
# ansible.builtin.user               Manage UNIX user accounts
# community.general.sudoers          Configure sudoers file
# community.general.xfails_user      User xfails override
# community.general.authorized_key   Manage SSH keys
```

**Decision tree for user/group management:**

```
What do you need?
├─ Manage user account → user module
├─ Manage group → group module
├─ Grant sudo access → community.general.sudoers
├─ Manage SSH keys → community.general.authorized_key
└─ Manage authentication → look for auth-related
```

### Category 4: Service Management

```bash
# Find service management modules
ansible-doc -F service

# Output:
# ansible.builtin.service       Manage services (sysvinit/upstart)
# ansible.builtin.systemd       Manage systemd services
# ansible.builtin.sysvinit      Manage sysvinit services
# community.general.runit       Runit service management
# community.general.openrc      OpenRC service management
```

**Decision tree for service management:**

```
What system are you using?
├─ Modern Linux (systemd) → systemd module
├─ Older systems (sysvinit/upstart) → service module
├─ BSD systems (runit) → community.general.runit
├─ Alpine Linux (OpenRC) → community.general.openrc
└─ Windows → community.windows.win_service
```

### Category 5: Command Execution

```bash
# Find command execution modules
ansible-doc -F command

# Output includes:
# ansible.builtin.command    Execute commands (NO pipes/redirects)
# ansible.builtin.shell      Execute shell commands (WITH pipes/redirects)
# ansible.builtin.script     Execute scripts on remote nodes
# ansible.builtin.raw        Execute commands with minimal processing
```

**Decision tree for command execution:**

```
How complex is your command?
├─ Simple command (no pipes/redirects) → command module
├─ Uses pipes, redirects, variables → shell module
├─ From script file → script module
├─ Need raw execution (bootstrap) → raw module
└─ Multiple commands in sequence → include_tasks or loop
```

### Category 6: Network Modules

```bash
# Find network-related modules
ansible-doc -F network

# Output:
# ansible.builtin.uri        Interact with web services
# community.general.dnspy    DNS operations
# community.general.ipify    Get public IP
```

**Search for specific network types:**

```bash
# Cisco IOS
ansible-doc -l | grep "cisco\|ios_"

# Juniper
ansible-doc -l | grep "juniper\|junos_"

# Arista EOS
ansible-doc -l | grep "arista\|eos_"

# Generic network
ansible-doc -l | grep "^community.network"
```

### Category 7: Cloud/Virtual Modules

```bash
# Find AWS modules
ansible-doc -l | grep "aws\|amazon"

# Output:
# amazon.aws.ec2
# amazon.aws.s3
# community.aws.s3

# Find Azure modules
ansible-doc -l | grep "azure\|microsoft"

# Output:
# azure.azcollection.azure_rm_virtualmachine
# microsoft.azure.*

# Find Google Cloud modules
ansible-doc -l | grep "gcp\|google"

# Find Docker modules
ansible-doc -l | grep "^community.docker"

# Find Kubernetes modules
ansible-doc -l | grep "^community.kubernetes"
```

### Category 8: Database Modules

```bash
# Find database modules
ansible-doc -F database

# Output:
# community.general.mysql_db
# community.postgresql.postgresql_db
# community.mongodb.mongodb
# community.general.influxdb

# Or search by specific database
ansible-doc -l | grep mysql
ansible-doc -l | grep postgres
ansible-doc -l | grep mongodb
```

### Category 9: Configuration Management

```bash
# Find configuration editing modules
ansible-doc -F config

# Better search:
ansible-doc -l | grep -E "template|config|lineinfile|edit"

# Output includes:
# ansible.builtin.template      Template files
# ansible.builtin.lineinfile    Edit lines in files
# ansible.builtin.copy          Copy with content
# community.general.ini_file    INI configuration
# community.general.xml         XML configuration
# community.general.json        JSON configuration
```

---

## Advanced Search Techniques

### 1. Multiple Keyword Search

```bash
# Search for modules matching ANY of multiple keywords
ansible-doc -l | grep -E "user|group|account"

# Search for modules matching ALL keywords
ansible-doc -l | grep "file" | grep "edit"

# Exclude certain keywords
ansible-doc -l | grep "file" | grep -v "state"

# Count results
ansible-doc -l | grep "service" | wc -l
```

### 2. Search with Pattern Matching

```bash
# Find modules starting with specific prefix
ansible-doc -l | grep "^ansible.builtin."

# Find collection-specific modules
ansible-doc -l | grep "^community.general"
ansible-doc -l | grep "^community.aws"
ansible-doc -l | grep "^amazon.aws"

# Find modules from multiple collections
ansible-doc -l | grep -E "^community\.|^amazon\."

# Find all core modules
ansible-doc -l | grep "^ansible\."
```

### 3. Search and Display Usage

```bash
# Find a module and immediately show its snippet
module=$(ansible-doc -l | grep "copy" | awk '{print $1}' | head -1)
ansible-doc -s "$module"

# Find and show full documentation
module=$(ansible-doc -l | grep "file" | head -1 | awk '{print $1}')
ansible-doc "$module" | less

# Find and show JSON info
module=$(ansible-doc -l | grep "service" | head -1 | awk '{print $1}')
ansible-doc -j "$module" | python3 -m json.tool
```

### 4. Fuzzy/Approximate Search

```bash
# Search with partial matching
ansible-doc -l | grep "serv"     # Matches: service, server, etc.
ansible-doc -l | grep "mang"     # Matches: manage, management, etc.
ansible-doc -l | grep "conf"     # Matches: config, configure, etc.

# Search within descriptions
ansible-doc -l | grep -i "manage.*user.*account"

# Prefix-based search
ansible-doc -l | grep -E "^ansible.builtin.[a-c]"
```

### 5. Search by Module Type (Plugins vs Modules)

```bash
# List all modules (default)
ansible-doc -l -t module | head -20

# List all filter plugins
ansible-doc -l -t filter

# List all test plugins
ansible-doc -l -t test

# List all lookup plugins
ansible-doc -l -t lookup

# List all callback plugins
ansible-doc -l -t callback

# Search within types
ansible-doc -l -t module | grep file
ansible-doc -l -t filter | grep string
ansible-doc -l -t test | grep file
```

### 6. Search by Parameter Support

```bash
# Find modules that support async
for m in $(ansible-doc -l | awk '{print $1}' | head -20); do
  if ansible-doc -j "$m" 2>/dev/null | jq -e '.["'$m'"].options.async_val' >/dev/null 2>&1; then
    echo "$m supports async"
  fi
done

# Find modules with check_mode support
for m in $(ansible-doc -l | awk '{print $1}' | head -20); do
  if ansible-doc -j "$m" 2>/dev/null | jq -e '.["'$m'"].supports_check_mode' >/dev/null 2>&1; then
    echo "$m supports check_mode"
  fi
done
```

---

## Practical Real-World Examples

### Example 1: Need to Copy Files - Don't Know Module Name

```bash
# Problem: "I need to copy a file to a remote server, but I don't know if it's 'cp', 'copy', 'transfer', etc."

# Step 1: Search
$ ansible-doc -F copy

# Output shows:
# ansible.builtin.copy        Copy files to remote locations
# ansible.builtin.fetch       Fetch files from remote nodes
# ansible.builtin.synchronize Synchronize files between systems

# Step 2: Choose the right one
# For copying TO remote: use 'copy'
$ ansible-doc copy

# Step 3: Get snippet
$ ansible-doc -s copy

# Result: YAML template ready to use
```

### Example 2: Need to Install Packages - Don't Know Package Manager Module Name

```bash
# Problem: "I need to install packages on different Linux systems, but don't know module names"

# Step 1: Find package modules
$ ansible-doc -F package

# Output shows multiple options

# Step 2: Find the specific one for your OS
# For Debian/Ubuntu:
$ ansible-doc apt

# For RHEL/CentOS 7:
$ ansible-doc yum

# For RHEL/CentOS 8+:
$ ansible-doc dnf

# Step 3: Use it in playbook
$ ansible-doc -s apt
```

### Example 3: Need to Edit Configuration Files - Multiple Options

```bash
# Problem: "I need to edit a config file - should I use 'edit', 'modify', 'change'?"

# Step 1: Search for relevant modules
$ ansible-doc -l | grep -E "template|config|edit|lineinfile"

# Output shows:
# ansible.builtin.copy
# ansible.builtin.lineinfile   - edit specific lines
# ansible.builtin.template     - from template
# community.general.ini_file   - INI format
# community.general.xml        - XML format
# community.general.json       - JSON format

# Step 2: Choose based on need
# For editing specific lines:
$ ansible-doc lineinfile

# For full file replacement:
$ ansible-doc template

# For INI files:
$ ansible-doc -l | grep ini_file | awk '{print $1}' | xargs ansible-doc
```

### Example 4: Need to Manage Users - Exact Name Unknown

```bash
# Problem: "Module name could be 'user', 'useradd', 'account', 'passwd'?"

# Step 1: Search
$ ansible-doc -F user

# Output:
# ansible.builtin.user          Manage user accounts
# ansible.builtin.user_facts    User and group info
# community.general.sudoers     Sudo config
# community.general.xfails_user User override

# Step 2: View documentation
$ ansible-doc user

# Step 3: Get snippet
$ ansible-doc -s user

# Result: Ready to use
```

### Example 5: Need to Manage Services - Multiple Options

```bash
# Problem: "Is it 'service', 'systemd', 'daemon'?"

# Step 1: Find service modules
$ ansible-doc -F service

# Output:
# ansible.builtin.service      Old-style service management
# ansible.builtin.systemd      systemd service management
# ansible.builtin.sysvinit     SysV init service management

# Step 2: Choose based on system
# For modern systems (systemd):
$ ansible-doc systemd

# For older systems:
$ ansible-doc service

# Step 3: Use
$ ansible-doc -s systemd
```

### Example 6: Need to Execute Commands - Multiple Options Exist

```bash
# Problem: "Is it 'exec', 'run', 'command', 'shell'?"

# Step 1: Find execution modules
$ ansible-doc -F command

# Output includes:
# ansible.builtin.command  Execute commands (no pipes/redirects)
# ansible.builtin.shell    Execute shell commands (with pipes)
# ansible.builtin.script   Execute scripts
# ansible.builtin.raw      Low-level commands

# Step 2: Choose based on complexity
# Simple command without pipes:
$ ansible-doc command

# With pipes or redirects:
$ ansible-doc shell

# From script file:
$ ansible-doc script
```

### Example 7: AWS Operations - Multiple Module Options

```bash
# Problem: "Multiple AWS modules - which one to use?"

# Step 1: Find AWS modules
$ ansible-doc -l | grep -E "aws|amazon"

# Output shows many options:
# amazon.aws.ec2
# amazon.aws.ec2_instance
# amazon.aws.s3
# community.aws.s3
# etc.

# Step 2: Search more specifically
# For EC2 instances:
$ ansible-doc -l | grep ec2_instance

# For S3:
$ ansible-doc -l | grep " s3" | head -5

# Step 3: View the one you need
$ ansible-doc amazon.aws.ec2_instance
$ ansible-doc amazon.aws.s3
```

---

## Search by Collection

### Finding Modules in Specific Collections

```bash
# List all community.general modules
ansible-doc -l | grep "^community.general" | head -20

# Count modules in a collection
ansible-doc -l | grep "^community.general" | wc -l

# List all AWS-related modules
ansible-doc -l | grep "aws\|amazon"

# Find what collections provide modules
ansible-doc -l | awk '{print $1}' | cut -d. -f1-2 | sort -u
```

### Finding Available Collections

```bash
# List installed collections
ansible-galaxy collection list

# Search for a collection
ansible-galaxy collection search wordpress

# Install a collection
ansible-galaxy collection install community.general

# Install from requirements file
ansible-galaxy collection install -r requirements.yml
```

### Search Within Collection

```bash
# Find specific module in collection
ansible-doc -l | grep "^community.general" | grep "mysql"

# Check if AWS collection provides specific functionality
ansible-doc -l | grep "^amazon.aws" | grep "database"

# Count different types within collection
ansible-doc -l | grep "^community.general" | wc -l
```

---

## Interactive Search Methods

### Method 1: Using Less Pager for Browsing

```bash
# Browse through all modules
ansible-doc -l | less

# Inside less, you can:
# /keyword  - search for keyword
# n         - next match
# N         - previous match
# q         - quit

# Example:
ansible-doc -l | less
# Type: /copy
# Press: n (to find next match)
```

### Method 2: Interactive Module Finder Script

```bash
#!/bin/bash
# save as: ansible-module-finder.sh

search_modules() {
  while true; do
    clear
    echo "=== Ansible 2.20 Module Finder ==="
    echo "Commands: list, search <term>, details <module>, quit"
    echo ""
    
    read -p "Enter command: " cmd arg
    
    case "$cmd" in
      quit)
        break
        ;;
      list)
        ansible-doc -l | less
        ;;
      search)
        echo ""
        echo "Searching for: $arg"
        echo "================="
        ansible-doc -l | grep -i "$arg"
        ;;
      details)
        ansible-doc "$arg" | less
        ;;
      *)
        echo "Unknown command"
        ;;
    esac
    
    read -p "Press Enter to continue..."
  done
}

search_modules
```

**Usage:**
```bash
chmod +x ansible-module-finder.sh
./ansible-module-finder.sh
```

### Method 3: Using FZF for Fuzzy Search

```bash
# Install fzf first (if not installed)
# brew install fzf  (macOS)
# apt-get install fzf  (Ubuntu/Debian)

# Interactive fuzzy search for modules
ansible-doc -l | fzf | awk '{print $1}' | xargs -I {} ansible-doc {}

# Fuzzy search and show snippet
ansible-doc -l | fzf | awk '{print $1}' | xargs -I {} ansible-doc -s {}

# Fuzzy search filters
ansible-doc -l -t filter | fzf | awk '{print $1}' | xargs -I {} ansible-doc -t filter {}
```

---

## Troubleshooting Search Issues

### Issue 1: Module Not Found in Search Results

```bash
# Problem: Can't find module you're looking for

# Solution 1: Check if collection is installed
ansible-galaxy collection list

# Solution 2: Verify the collection name
ansible-galaxy collection search "what_you_want"

# Solution 3: Install missing collection
ansible-galaxy collection install community.general

# Solution 4: Try broader search
ansible-doc -l | grep "part"

# Solution 5: Check if module is deprecated
ansible-doc -l | grep deprecated
```

### Issue 2: Too Many Search Results

```bash
# Problem: Too many modules in results
# Solution: Narrow down the search

# Add more specific keywords
ansible-doc -l | grep "file" | grep "edit"

# Use regex patterns
ansible-doc -l | grep -E "^community\.general\..*file"

# Limit number of results
ansible-doc -l | grep "service" | head -10

# Count before viewing
ansible-doc -l | grep "file" | wc -l  # Check count first
```

### Issue 3: Don't Know What to Search For

```bash
# Problem: Not sure what keyword to use

# Solution 1: Browse by category
ansible-doc -l | grep "^ansible.builtin" | head -30

# Solution 2: List collections
ansible-doc -l | awk '{print $1}' | cut -d. -f1-2 | sort -u

# Solution 3: Describe what you want
ansible-doc -l | grep -E "copy|move|transfer"

# Solution 4: Look at collection overview
ansible-galaxy collection list
```

### Issue 4: Module Exists But Not in Your Version

```bash
# Check your Ansible version
$ ansible --version
# Output: ansible [core 2.20.0]

# Check when module was added
$ ansible-doc copy | grep -i "version_added\|added in"

# If module is newer:
# 1. Upgrade Ansible
pip install --upgrade ansible

# 2. Or check alternative modules
ansible-doc -l | grep "your_functionality"

# 3. Check 2.20 docs online
# https://docs.ansible.com/ansible/2.20/
```

### Issue 5: Collection Module Not Accessible

```bash
# Error: Module collection not found

# Problem: Collection not installed
# Solution:

# Step 1: Verify collection exists
ansible-galaxy collection search community.general

# Step 2: Install it
ansible-galaxy collection install community.general

# Step 3: Try accessing module again
ansible-doc community.general.apt_repository

# Step 4: If still failing, reinstall Ansible
pip install --upgrade ansible
```

---

## Quick Reference Table

### Common Search Scenarios and Solutions

| What You Want | Search Command | Best Module | Alternative |
|---|---|---|---|
| **Copy files** | `ansible-doc -F copy` | copy | fetch (reverse) |
| **Manage files/dirs** | `ansible-doc -F file` | file | - |
| **Install packages** | `ansible-doc -F package` | apt/yum/dnf | pip (Python) |
| **Manage users** | `ansible-doc -F user` | user | - |
| **Manage groups** | `ansible-doc -F group` | group | - |
| **Manage services** | `ansible-doc -F service` | systemd/service | - |
| **Edit config files** | `ansible-doc -l \| grep lineinfile` | lineinfile | template |
| **Run commands** | `ansible-doc -F command` | shell (if pipes) | command (simple) |
| **Get remote data** | `ansible-doc -F fetch` | fetch | slurp |
| **Template files** | `ansible-doc -F template` | template | copy |
| **Configure AWS** | `ansible-doc -l \| grep aws` | amazon.aws.* | community.aws.* |
| **Configure Azure** | `ansible-doc -l \| grep azure` | azure.azcollection.* | - |
| **Docker operations** | `ansible-doc -l \| grep docker` | community.docker.* | - |
| **Kubernetes** | `ansible-doc -l \| grep kubernetes` | community.kubernetes.* | - |
| **Use filters** | `ansible-doc -l -t filter` | [specific filter] | - |
| **Use tests** | `ansible-doc -l -t test` | [specific test] | - |

---

## Best Practices for Module Search

### 1. Start Broad, Then Narrow Down

```bash
# First: How many total modules?
ansible-doc -l | wc -l

# Second: Broad search
ansible-doc -F "what_you_want"

# Third: Review first 10 results
ansible-doc -l | grep "broad_term" | head -10

# Fourth: Deep dive into one
ansible-doc "module_name"
```

### 2. Use Documentation Progressively

```bash
# Step 1: List matching modules
ansible-doc -l | grep "search_term"

# Step 2: View module description
ansible-doc "module_name" | head -20

# Step 3: View full documentation
ansible-doc "module_name"

# Step 4: Get YAML snippet
ansible-doc -s "module_name"

# Step 5: Check JSON for parsing
ansible-doc -j "module_name" | jq '.[] | keys'
```

### 3. Keep Common Searches Handy

```bash
# Add to ~/.bashrc or ~/.zshrc for quick access

# File operations
alias adoc-copy='ansible-doc -F copy'
alias adoc-file='ansible-doc -F file'

# Package management
alias adoc-apt='ansible-doc apt'
alias adoc-yum='ansible-doc yum'
alias adoc-pip='ansible-doc pip'

# User/group
alias adoc-user='ansible-doc -F user'
alias adoc-group='ansible-doc -F group'

# Service management
alias adoc-service='ansible-doc -F service'
alias adoc-systemd='ansible-doc systemd'

# Command execution
alias adoc-shell='ansible-doc shell'
alias adoc-command='ansible-doc command'

# Listing
alias adoc-list='ansible-doc -l | less'
alias adoc-filters='ansible-doc -l -t filter'
```

### 4. Create a Module Reference Sheet

```bash
#!/bin/bash
# Create personal module reference

mkdir -p ~/ansible_reference

# Common modules to document
modules=(
  "copy" "file" "template"
  "apt" "yum" "pip"
  "user" "group"
  "service" "systemd"
  "command" "shell" "script"
)

for module in "${modules[@]}"; do
  echo "=== $module ===" > ~/ansible_reference/$module.txt
  ansible-doc "$module" >> ~/ansible_reference/$module.txt
done

echo "Reference created in ~/ansible_reference/"
```

---

## Real-World Workflow Examples

### Workflow 1: Complete Task with Unknown Module Name

```bash
# Task: "Install nginx on Ubuntu server"

# Step 1: Find package manager module
$ ansible-doc -F package
# See: ansible.builtin.apt (for Debian/Ubuntu)

# Step 2: View full documentation
$ ansible-doc apt

# Step 3: Get YAML snippet
$ ansible-doc -s apt

# Step 4: Modify and use
$ ansible-doc -s apt > my_task.yml
# Edit my_task.yml

# Result: Ready to use in playbook
```

### Workflow 2: Find Alternative Modules

```bash
# Task: "Stop a service, but not sure about module"

# Step 1: Search for service modules
$ ansible-doc -l | grep -E "service|systemd|daemon"

# Output shows:
# ansible.builtin.service      - sysvinit/upstart
# ansible.builtin.systemd      - systemd

# Step 2: Compare both
$ ansible-doc service | head -30
$ ansible-doc systemd | head -30

# Step 3: Choose based on OS
# Modern: systemd
# Legacy: service

# Step 4: Use
$ ansible-doc -s systemd
```

### Workflow 3: Find Multiple Related Modules

```bash
# Task: "Setup web server (Nginx) - need multiple modules"

# Find relevant modules
$ ansible-doc -F package    # Install nginx
$ ansible-doc -F service    # Start nginx service
$ ansible-doc -F template   # Configure nginx
$ ansible-doc -F file       # Manage directories

# Get snippets for each
$ ansible-doc -s apt > install.yml
$ ansible-doc -s systemd > service.yml
$ ansible-doc -s template > config.yml
$ ansible-doc -s file > dirs.yml

# Combine into playbook
```

---

## Ansible 2.20 Specific Tips

### Version-Specific Search

```bash
# Check your version
$ ansible --version
ansible [core 2.20.0]

# Find modules new in 2.20
$ ansible-doc -j -l 2>/dev/null | python3 << 'EOF'
import json, sys
modules = json.load(sys.stdin)
for mod, info in modules.items():
    if "2.20" in str(info.get('version_added', '')):
        print(f"{mod}: {info.get('version_added')}")
EOF

# Find modules available in 2.20
$ ansible-doc <module_name> | grep "version_added\|added in"
```

### Collection Updates in 2.20

```bash
# Check for new collections
$ ansible-galaxy collection list

# Upgrade existing collections
$ ansible-galaxy collection install --upgrade community.general

# Install latest versions
$ ansible-galaxy collection install --force community.general
```

---

## Summary: Quick Start Guide

### When You Don't Know the Module Name:

#### **Quick Answer:**

Use this command:
```bash
ansible-doc -F <keyword>
```

Or this:
```bash
ansible-doc -l | grep <keyword>
```

#### **Complete Workflow:**

```bash
# 1. Search
ansible-doc -F what_you_need

# 2. View full docs
ansible-doc module_name

# 3. Get snippet
ansible-doc -s module_name

# 4. Check JSON
ansible-doc -j module_name | jq .

# 5. Use in playbook
```

#### **If First Search Doesn't Work:**

```bash
# Try case-insensitive
ansible-doc -l | grep -i keyword

# Try multiple keywords
ansible-doc -l | grep word1 | grep word2

# List collection modules
ansible-doc -l | grep "^collection_name"

# Search descriptions
ansible-doc -l | grep -i "what you want"
```

---

## Conclusion

**Key Takeaways:**

1. **Primary method**: `ansible-doc -F <keyword>` - Most direct and fastest
2. **Alternative**: `ansible-doc -l | grep <keyword>` - More flexible
3. **Case-insensitive**: Add `-i` flag to grep for broader matching
4. **Multiple keywords**: Chain grep commands for narrow results
5. **Collection awareness**: Understand modules come from different collections
6. **Progressive discovery**: Start broad, narrow down, then deep dive

**With these techniques, you'll be able to find any Ansible module even when you don't know its exact name!**

### Final Checklist:

- [ ] Know how to use `ansible-doc -F`
- [ ] Understand `ansible-doc -l | grep`
- [ ] Can use case-insensitive search
- [ ] Can combine multiple search terms
- [ ] Know how to view module documentation
- [ ] Can get YAML snippets
- [ ] Understand module naming patterns
- [ ] Can search within collections
- [ ] Know how to install collections
- [ ] Can troubleshoot missing modules

**Happy module hunting! 🔍**
