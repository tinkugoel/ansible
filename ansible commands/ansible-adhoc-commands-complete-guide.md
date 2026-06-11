# Ansible Ad-Hoc Commands: Complete Interview-Ready Guide

## Table of Contents
1. [What Are Ad-Hoc Commands?](#what-are-ad-hoc-commands)
2. [Ad-Hoc Command Syntax](#ad-hoc-command-syntax)
3. [All Module Usage with Scenarios](#all-module-usage-with-scenarios)
4. [Complete Command Reference](#complete-command-reference)
5. [Real-World Scenarios](#real-world-scenarios)
6. [Interview Questions](#interview-questions)
7. [Troubleshooting](#troubleshooting)

---

## What Are Ad-Hoc Commands?

### Simple Definition

```
Ad-Hoc Commands = Running Ansible tasks WITHOUT a playbook

Uses:
├─ Quick one-off tasks
├─ System administration
├─ Testing and troubleshooting
├─ Batch operations
└─ No need for playbook overhead
```

### When to Use Ad-Hoc Commands

```
✓ USE Ad-Hoc when:
├─ Quick, one-time task
├─ Testing connectivity
├─ Running single command on many hosts
├─ Immediate troubleshooting
└─ Don't need to save task for later

✗ USE Playbooks when:
├─ Complex multi-step tasks
├─ Need to reuse the automation
├─ Multiple modules involved
├─ Want to track changes
└─ Need version control
```

### Ad-Hoc vs Playbook

```
┌─────────────────────────────────────────┐
│ AD-HOC COMMANDS                         │
├─────────────────────────────────────────┤
│ Command line only                       │
│ Single task                             │
│ No YAML file                            │
│ Quick execution                         │
│ Perfect for one-off tasks               │
│ Example:                                │
│ $ ansible all -m ping                   │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│ PLAYBOOKS                               │
├─────────────────────────────────────────┤
│ YAML file                               │
│ Multiple tasks                          │
│ Complex workflows                       │
│ Reusable automation                     │
│ Version controlled                      │
│ Example:                                │
│ $ ansible-playbook playbook.yml         │
└─────────────────────────────────────────┘
```

---

## Ad-Hoc Command Syntax

### Basic Syntax

```bash
ansible <host_pattern> -m <module_name> -a <module_arguments>

Examples:
├─ ansible all -m ping
├─ ansible webservers -m service -a "name=nginx state=started"
├─ ansible localhost -m copy -a "src=/tmp/file dest=/tmp/file2"
└─ ansible servers -m shell -a "echo 'Hello World'"
```

### Full Syntax with Options

```bash
ansible <host_pattern> \
  -i <inventory_file> \
  -m <module_name> \
  -a <module_arguments> \
  -u <username> \
  -k <ask_for_password> \
  -K <ask_for_become_password> \
  -b <become> \
  -e <extra_vars> \
  -v <verbose> \
  --check <dry_run> \
  --syntax-check
```

### Common Options Explained

```bash
-i <inventory>          Specify inventory file/host
-m <module>            Module to run (copy, service, shell, etc.)
-a <args>              Module arguments
-u <user>              Remote username
-k                     Ask for SSH password
-K                     Ask for become password (sudo)
-b                     Use become (sudo)
-e <vars>              Extra variables
-v                     Verbose (show details)
-vv                    More verbose
-vvv                   Very verbose
-f <forks>             Number of parallel connections
--check                Dry run (don't make changes)
--syntax-check         Check YAML syntax only
--diff                 Show differences
-T <timeout>           Connection timeout
```

---

## All Module Usage with Scenarios

### 1. PING Module (Test Connectivity)

#### What it does
```
Tests if hosts are reachable and Ansible can connect
```

#### Syntax
```bash
ansible <host> -m ping
```

#### Scenarios

**Scenario 1.1: Test single host**
```bash
ansible localhost -m ping
# Output: localhost | SUCCESS => { "ping": "pong" }
```

**Scenario 1.2: Test group of hosts**
```bash
ansible webservers -m ping
# Tests all hosts in 'webservers' group
```

**Scenario 1.3: Test all hosts**
```bash
ansible all -m ping
# Tests every host in inventory
```

**Scenario 1.4: Test with verbose output**
```bash
ansible all -m ping -v
# Shows more detail about connections
```

**Scenario 1.5: Ping with custom inventory**
```bash
ansible all -i /path/to/inventory -m ping
# Uses custom inventory file
```

---

### 2. COMMAND Module (Execute Commands)

#### What it does
```
Runs commands on remote hosts (no shell features)
```

#### Syntax
```bash
ansible <host> -m command -a "command_here"
# OR shorter:
ansible <host> -a "command_here"  # command is default
```

#### Scenarios

**Scenario 2.1: Simple command**
```bash
ansible all -m command -a "whoami"
# Shows which user runs the command
```

**Scenario 2.2: Command with output capture**
```bash
ansible all -m command -a "date"
# Gets current date on all hosts
```

**Scenario 2.3: List files**
```bash
ansible webservers -m command -a "ls -la /var/www"
# Lists directory contents
```

**Scenario 2.4: Check file existence**
```bash
ansible servers -m command -a "test -f /etc/config && echo 'exists'"
# Checks if file exists
```

**Scenario 2.5: Get system info**
```bash
ansible all -m command -a "uname -a"
# Gets OS information
```

**Scenario 2.6: Command with register (for playbooks)**
```bash
ansible all -m command -a "df -h" --register result
# Stores output in result
```

---

### 3. SHELL Module (Execute Shell Commands)

#### What it does
```
Runs commands WITH shell features (pipes, redirects, variables)
```

#### Syntax
```bash
ansible <host> -m shell -a "command_here"
```

#### Scenarios

**Scenario 3.1: Command with pipe**
```bash
ansible all -m shell -a "ps aux | grep nginx"
# Use pipe (shell feature)
```

**Scenario 3.2: Command with redirect**
```bash
ansible servers -m shell -a "echo 'Hello' > /tmp/file.txt"
# Use redirect (shell feature)
```

**Scenario 3.3: Command with AND operator**
```bash
ansible web -m shell -a "cd /var/www && ls -la"
# Use && (shell feature)
```

**Scenario 3.4: Command with OR operator**
```bash
ansible all -m shell -a "systemctl status nginx || echo 'not running'"
# Use || (shell feature)
```

**Scenario 3.5: Command with variables**
```bash
ansible servers -m shell -a "echo $USER"
# Access environment variables
```

**Scenario 3.6: Multiple commands**
```bash
ansible all -m shell -a "hostname; whoami; date"
# Run multiple commands
```

---

### 4. COPY Module (Transfer Files)

#### What it does
```
Copy files from control node to remote hosts
```

#### Syntax
```bash
ansible <host> -m copy -a "src=<source> dest=<destination>"
```

#### Scenarios

**Scenario 4.1: Copy single file**
```bash
ansible webservers -m copy -a "src=/tmp/index.html dest=/var/www/html/"
# Copy HTML file to web servers
```

**Scenario 4.2: Copy with owner and permissions**
```bash
ansible servers -m copy -a "src=/tmp/config dest=/etc/app/config owner=root group=root mode=0600"
# Set ownership and permissions
```

**Scenario 4.3: Copy directory**
```bash
ansible web -m copy -a "src=/tmp/files/ dest=/var/www/files/"
# Copy entire directory (with trailing /)
```

**Scenario 4.4: Copy with content**
```bash
ansible all -m copy -a "content='Hello World' dest=/tmp/hello.txt"
# Create file with content
```

**Scenario 4.5: Copy with backup**
```bash
ansible servers -m copy -a "src=/tmp/app.conf dest=/etc/app/app.conf backup=yes"
# Backup original before overwriting
```

**Scenario 4.6: Copy multiple files to multiple hosts**
```bash
ansible webservers -m copy -a "src=/local/path/file.txt dest=/remote/path/"
# To all hosts in group
```

---

### 5. FETCH Module (Download Files)

#### What it does
```
Download files from remote hosts to control node
```

#### Syntax
```bash
ansible <host> -m fetch -a "src=<remote_path> dest=<local_path>"
```

#### Scenarios

**Scenario 5.1: Fetch single file**
```bash
ansible webservers -m fetch -a "src=/var/log/nginx/access.log dest=/tmp/logs/"
# Download nginx logs
```

**Scenario 5.2: Fetch with flat option**
```bash
ansible servers -m fetch -a "src=/etc/hostname dest=/tmp/hostnames/ flat=yes"
# flat=yes doesn't create host subdirs
```

**Scenario 5.3: Fetch entire directory**
```bash
ansible all -m fetch -a "src=/var/log/ dest=/backup/logs/"
# Download entire log directory
```

**Scenario 5.4: Fetch multiple files**
```bash
ansible webservers -m fetch -a "src=/var/www/index.html dest=/backup/"
# From all hosts in group
```

---

### 6. FILE Module (Manage Files/Directories)

#### What it does
```
Create, delete, or modify file properties
```

#### Syntax
```bash
ansible <host> -m file -a "path=<path> state=<state>"
```

#### Scenarios

**Scenario 6.1: Create directory**
```bash
ansible servers -m file -a "path=/var/www/html state=directory mode=0755"
# Create directory with permissions
```

**Scenario 6.2: Create empty file**
```bash
ansible all -m file -a "path=/tmp/testfile state=touch"
# Create empty file
```

**Scenario 6.3: Change permissions**
```bash
ansible web -m file -a "path=/var/www/html mode=0755"
# Change directory permissions
```

**Scenario 6.4: Change owner**
```bash
ansible servers -m file -a "path=/var/www owner=www-data group=www-data"
# Change ownership
```

**Scenario 6.5: Create symlink**
```bash
ansible all -m file -a "src=/var/www/current dest=/var/www/active state=link"
# Create symbolic link
```

**Scenario 6.6: Delete file**
```bash
ansible servers -m file -a "path=/tmp/oldfile state=absent"
# Delete file
```

**Scenario 6.7: Delete directory**
```bash
ansible all -m file -a "path=/tmp/olddir state=absent"
# Delete directory
```

---

### 7. APT/YUM Module (Install Packages)

#### Syntax - APT (Debian/Ubuntu)
```bash
ansible <host> -m apt -a "name=<package> state=<state>"
```

#### Syntax - YUM (RedHat/CentOS)
```bash
ansible <host> -m yum -a "name=<package> state=<state>"
```

#### Scenarios

**Scenario 7.1: Install single package**
```bash
ansible webservers -m apt -a "name=nginx state=present"
# Install nginx on Ubuntu/Debian
```

**Scenario 7.2: Install multiple packages**
```bash
ansible servers -m apt -a "name=vim,curl,git state=present"
# Install multiple packages (comma separated)
```

**Scenario 7.3: Update package**
```bash
ansible all -m apt -a "name=nginx state=latest"
# Upgrade to latest version
```

**Scenario 7.4: Remove package**
```bash
ansible web -m apt -a "name=apache2 state=absent"
# Uninstall package
```

**Scenario 7.5: Install with cache update**
```bash
ansible servers -m apt -a "name=nginx state=present update_cache=yes"
# Update apt cache before install
```

**Scenario 7.6: YUM install (RedHat)**
```bash
ansible redhat_servers -m yum -a "name=httpd state=present"
# Install Apache on RedHat/CentOS
```

**Scenario 7.7: Install from repository**
```bash
ansible all -m apt -a "name=docker.io state=present"
# Install specific package
```

---

### 8. SERVICE Module (Manage Services)

#### What it does
```
Start, stop, restart services
```

#### Syntax
```bash
ansible <host> -m service -a "name=<service> state=<state>"
```

#### Scenarios

**Scenario 8.1: Start service**
```bash
ansible webservers -m service -a "name=nginx state=started"
# Start nginx
```

**Scenario 8.2: Stop service**
```bash
ansible servers -m service -a "name=nginx state=stopped"
# Stop nginx
```

**Scenario 8.3: Restart service**
```bash
ansible all -m service -a "name=nginx state=restarted"
# Restart nginx
```

**Scenario 8.4: Reload service**
```bash
ansible web -m service -a "name=nginx state=reloaded"
# Reload without restart
```

**Scenario 8.5: Enable service on boot**
```bash
ansible servers -m service -a "name=nginx enabled=yes"
# Enable on boot
```

**Scenario 8.6: Disable service on boot**
```bash
ansible all -m service -a "name=nginx enabled=no"
# Disable on boot
```

**Scenario 8.7: Start and enable**
```bash
ansible web -m service -a "name=nginx state=started enabled=yes"
# Start now and on boot
```

---

### 9. LINEINFILE Module (Edit Text Files)

#### What it does
```
Add, remove, or modify lines in files
```

#### Syntax
```bash
ansible <host> -m lineinfile -a "path=<file> line=<line> regexp=<pattern>"
```

#### Scenarios

**Scenario 9.1: Add line to file**
```bash
ansible servers -m lineinfile -a "path=/etc/hosts line='192.168.1.1 myhost'"
# Add hostname to hosts file
```

**Scenario 9.2: Replace line**
```bash
ansible all -m lineinfile -a "path=/etc/config regexp='^oldvalue' line='newvalue'"
# Replace line matching pattern
```

**Scenario 9.3: Remove line**
```bash
ansible web -m lineinfile -a "path=/etc/file regexp='^todelete' state=absent"
# Remove line matching pattern
```

**Scenario 9.4: Add line before pattern**
```bash
ansible servers -m lineinfile -a "path=/etc/file line='newline' insertbefore='^pattern'"
# Insert before matching line
```

**Scenario 9.5: Add line after pattern**
```bash
ansible all -m lineinfile -a "path=/etc/file line='newline' insertafter='^pattern'"
# Insert after matching line
```

**Scenario 9.6: Create file with line if not exists**
```bash
ansible web -m lineinfile -a "path=/etc/newfile line='content' create=yes"
# Create file if doesn't exist
```

---

### 10. USER Module (Manage Users)

#### What it does
```
Create, modify, delete user accounts
```

#### Syntax
```bash
ansible <host> -m user -a "name=<username> state=<state>"
```

#### Scenarios

**Scenario 10.1: Create user**
```bash
ansible servers -m user -a "name=appuser state=present"
# Create new user
```

**Scenario 10.2: Create user with home directory**
```bash
ansible all -m user -a "name=appuser home=/home/appuser createhome=yes state=present"
# Create with home dir
```

**Scenario 10.3: Create user with specific UID**
```bash
ansible web -m user -a "name=appuser uid=1001 state=present"
# Create with specific UID
```

**Scenario 10.4: Add user to group**
```bash
ansible servers -m user -a "name=appuser groups=sudo state=present"
# Add to sudo group
```

**Scenario 10.5: Remove user**
```bash
ansible all -m user -a "name=olduser state=absent"
# Delete user
```

**Scenario 10.6: Remove user and home**
```bash
ansible web -m user -a "name=olduser state=absent remove=yes"
# Delete user and home directory
```

**Scenario 10.7: Set user shell**
```bash
ansible servers -m user -a "name=appuser shell=/bin/bash state=present"
# Set shell
```

---

### 11. GROUP Module (Manage Groups)

#### What it does
```
Create, modify, delete groups
```

#### Syntax
```bash
ansible <host> -m group -a "name=<groupname> state=<state>"
```

#### Scenarios

**Scenario 11.1: Create group**
```bash
ansible servers -m group -a "name=appgroup state=present"
# Create group
```

**Scenario 11.2: Create with GID**
```bash
ansible all -m group -a "name=appgroup gid=1001 state=present"
# Create with specific GID
```

**Scenario 11.3: Delete group**
```bash
ansible web -m group -a "name=oldgroup state=absent"
# Delete group
```

---

### 12. STAT Module (Get File Info)

#### What it does
```
Get file attributes and information
```

#### Syntax
```bash
ansible <host> -m stat -a "path=<path>"
```

#### Scenarios

**Scenario 12.1: Check if file exists**
```bash
ansible all -m stat -a "path=/etc/config"
# Get file info (includes exists: true/false)
```

**Scenario 12.2: Check file permissions**
```bash
ansible servers -m stat -a "path=/var/www"
# Get directory permissions and ownership
```

**Scenario 12.3: Check if path is directory**
```bash
ansible web -m stat -a "path=/var/www"
# Check isdir attribute
```

**Scenario 12.4: Get file size**
```bash
ansible all -m stat -a "path=/var/log/app.log"
# Get file size and other attributes
```

---

### 13. SYNCHRONIZE Module (Sync Directories)

#### What it does
```
Sync directories between control node and remote hosts
```

#### Syntax
```bash
ansible <host> -m synchronize -a "src=<source> dest=<destination>"
```

#### Scenarios

**Scenario 13.1: Sync to remote**
```bash
ansible webservers -m synchronize -a "src=/local/html dest=/var/www/html"
# Push files to remote
```

**Scenario 13.2: Sync from remote (pull)**
```bash
ansible servers -m synchronize -a "src=/var/log dest=/backup/logs mode=pull"
# Pull files from remote
```

**Scenario 13.3: Sync with delete**
```bash
ansible web -m synchronize -a "src=/source dest=/dest delete=yes"
# Delete files not in source
```

---

### 14. SETUP Module (Gather Facts)

#### What it does
```
Gather system information (facts) about hosts
```

#### Syntax
```bash
ansible <host> -m setup
```

#### Scenarios

**Scenario 14.1: Get all facts**
```bash
ansible all -m setup
# Get all system information
```

**Scenario 14.2: Get specific fact**
```bash
ansible servers -m setup -a "filter=ansible_os_family"
# Get only OS family
```

**Scenario 14.3: Get network facts**
```bash
ansible all -m setup -a "filter=ansible_*_ipv4*"
# Get IP information
```

**Scenario 14.4: Get CPU info**
```bash
ansible web -m setup -a "filter=ansible_processor*"
# Get processor information
```

---

### 15. ASSERT Module (Check Conditions)

#### What it does
```
Assert conditions (for validation)
```

#### Syntax
```bash
ansible <host> -m assert -a "that=<condition>"
```

#### Scenarios

**Scenario 15.1: Assert variable value**
```bash
ansible all -m assert -a "that='myvalue' == 'myvalue'" -e "myvalue=myvalue"
# Check if condition is true
```

---

### 16. DEBUG Module (Print Messages)

#### What it does
```
Print messages and variables
```

#### Syntax
```bash
ansible <host> -m debug -a "msg=<message>"
```

#### Scenarios

**Scenario 16.1: Print simple message**
```bash
ansible all -m debug -a "msg='Hello World'"
# Print message
```

**Scenario 16.2: Print variable**
```bash
ansible servers -m debug -a "var=ansible_os_family"
# Print variable value
```

---

### 17. TEMPLATE Module (Create from Template)

#### What it does
```
Create files from Jinja2 templates
```

#### Syntax
```bash
ansible <host> -m template -a "src=<template> dest=<destination>"
```

#### Scenarios

**Scenario 17.1: Deploy config from template**
```bash
ansible webservers -m template -a "src=/tmp/nginx.j2 dest=/etc/nginx/nginx.conf"
# Create nginx config from template
```

---

### 18. SHELL vs COMMAND - When to Use Which

```
COMMAND:
├─ No pipes
├─ No redirects
├─ No variables
└─ Example: ls -la /tmp

SHELL:
├─ With pipes
├─ With redirects
├─ With variables
└─ Example: ps aux | grep nginx > output.txt
```

---

## Complete Command Reference

### Essential Ad-Hoc Commands (Cheat Sheet)

```bash
# CONNECTIVITY
ansible all -m ping                              # Test all hosts
ansible webservers -m ping                       # Test group

# EXECUTE COMMANDS
ansible all -m command -a "whoami"              # Command (no shell)
ansible all -m shell -a "ps aux | grep nginx"  # Shell (with pipes)

# FILE OPERATIONS
ansible servers -m copy -a "src=/tmp/file dest=/tmp/file2"     # Copy
ansible all -m fetch -a "src=/etc/hosts dest=/tmp/"            # Download
ansible web -m file -a "path=/tmp/dir state=directory"         # Create dir
ansible servers -m file -a "path=/tmp/file mode=0644"          # Set perms

# PACKAGE MANAGEMENT
ansible all -m apt -a "name=nginx state=present"               # Install (APT)
ansible servers -m apt -a "name=nginx state=absent"            # Remove (APT)
ansible web -m apt -a "update_cache=yes"                       # Update cache

# SERVICE MANAGEMENT
ansible servers -m service -a "name=nginx state=started"       # Start
ansible all -m service -a "name=nginx state=restarted"         # Restart
ansible web -m service -a "name=nginx enabled=yes"             # Enable

# TEXT FILE EDITING
ansible servers -m lineinfile -a "path=/etc/hosts line='192.168.1.1 host'"

# USER/GROUP MANAGEMENT
ansible all -m user -a "name=user1 state=present"              # Create user
ansible servers -m group -a "name=group1 state=present"        # Create group

# FILE INFO
ansible all -m stat -a "path=/etc/passwd"                      # Get file info

# INFORMATION GATHERING
ansible all -m setup                                            # Get all facts
ansible servers -m setup -a "filter=ansible_os_family"         # Specific fact

# SYNCHRONIZE
ansible webservers -m synchronize -a "src=/source dest=/dest"  # Sync

# BECOME (SUDO)
ansible all -m command -a "whoami" -b                          # Run with sudo
ansible servers -m service -a "name=nginx state=started" -b -K # Sudo + password

# EXTRA VARIABLES
ansible all -m debug -a "msg={{ myvar }}" -e "myvar=value"    # Pass variables

# DRY RUN
ansible all -m copy -a "src=/tmp/f dest=/tmp/f2" --check      # Test only
```

---

## Real-World Scenarios

### Scenario 1: Check Connectivity to All Servers

```bash
ansible all -m ping
# Quickly verify all servers are reachable
```

### Scenario 2: Install Nginx on All Web Servers

```bash
ansible webservers -m apt -a "name=nginx state=present" -u ubuntu
# Install package, specify username
```

### Scenario 3: Start/Stop Service on Specific Group

```bash
ansible webservers -m service -a "name=nginx state=started" -b
# Start nginx with sudo
```

### Scenario 4: Get System Information

```bash
ansible all -m setup -a "filter=ansible_processor*"
# Get CPU information from all hosts
```

### Scenario 5: Add Line to Multiple Hosts

```bash
ansible servers -m lineinfile -a "path=/etc/hosts line='10.0.0.1 newhost'"
# Add entry to hosts file on all servers
```

### Scenario 6: Download Logs from All Servers

```bash
ansible webservers -m fetch -a "src=/var/log/nginx/access.log dest=/backup/logs/ flat=yes"
# Collect logs from all web servers
```

### Scenario 7: Create User on Multiple Hosts

```bash
ansible servers -m user -a "name=deploy state=present home=/home/deploy createhome=yes" -b
# Create deploy user with sudo
```

### Scenario 8: Install Multiple Packages

```bash
ansible all -m apt -a "name=vim,curl,git,wget state=present update_cache=yes" -b
# Install multiple packages
```

### Scenario 9: Check if Service is Running

```bash
ansible webservers -m shell -a "systemctl is-active nginx && echo 'Running' || echo 'Stopped'"
# Check service status with output
```

### Scenario 10: Backup Configuration Files

```bash
ansible servers -m shell -a "cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.backup" -b
# Backup before changes
```

### Scenario 11: Get File Permissions

```bash
ansible web -m stat -a "path=/var/www" | grep -i mode
# Check directory permissions
```

### Scenario 12: Update All Packages

```bash
ansible all -m apt -a "update_cache=yes" -b
# Update package cache on all servers
```

### Scenario 13: Synchronize Code

```bash
ansible webservers -m synchronize -a "src=/var/code/ dest=/var/www/app/"
# Deploy application code
```

### Scenario 14: Remove Old Users

```bash
ansible servers -m user -a "name=olduser state=absent remove=yes" -b
# Remove user and home directory
```

### Scenario 15: Change File Ownership

```bash
ansible webservers -m file -a "path=/var/www owner=www-data group=www-data recurse=yes" -b
# Change ownership recursively
```

---

## Interview Questions

### Basic Level

#### Q1: What is an Ansible ad-hoc command?

**Answer:**
An Ansible ad-hoc command is a way to execute a single task on one or more hosts without needing to create a playbook. It's used for quick, one-time operations and is run directly from the command line.

**Example:**
```bash
ansible all -m ping
ansible webservers -m service -a "name=nginx state=started"
```

#### Q2: What is the basic syntax of an ad-hoc command?

**Answer:**
```bash
ansible <host_pattern> -m <module_name> -a <module_arguments>
```

- `<host_pattern>`: Target hosts (all, webservers, localhost)
- `-m`: Module to use (ping, copy, service, etc.)
- `-a`: Arguments for the module

#### Q3: What is the difference between `command` and `shell` modules?

**Answer:**
- **command**: Executes commands without shell features (no pipes, redirects, variables)
- **shell**: Executes commands WITH shell features (pipes, redirects, environment variables)

**Example:**
```bash
# command (won't work - pipe not supported)
ansible all -m command -a "ps aux | grep nginx"

# shell (will work - pipe supported)
ansible all -m shell -a "ps aux | grep nginx"
```

#### Q4: How do you run commands with sudo using ad-hoc?

**Answer:**
```bash
ansible servers -m service -a "name=nginx state=started" -b
# -b flag enables become (sudo)

ansible servers -m service -a "name=nginx state=started" -b -K
# -K asks for sudo password
```

#### Q5: What is the default module if you don't specify -m?

**Answer:**
The `command` module is the default. So these are equivalent:
```bash
ansible all -a "whoami"
ansible all -m command -a "whoami"
```

---

### Intermediate Level

#### Q6: How do you copy a file to multiple hosts?

**Answer:**
```bash
ansible webservers -m copy -a "src=/tmp/index.html dest=/var/www/html/"
# Copies to all hosts in 'webservers' group
```

#### Q7: How do you install packages on multiple hosts using ad-hoc?

**Answer:**
```bash
# Single package
ansible all -m apt -a "name=nginx state=present" -b

# Multiple packages
ansible servers -m apt -a "name=vim,curl,git state=present update_cache=yes" -b
```

#### Q8: How do you gather system information from hosts?

**Answer:**
```bash
# Get all facts
ansible all -m setup

# Get specific fact
ansible servers -m setup -a "filter=ansible_os_family"

# Get IP information
ansible all -m setup -a "filter=ansible_default_ipv4"
```

#### Q9: How do you edit a configuration file on multiple hosts?

**Answer:**
```bash
# Add a line
ansible servers -m lineinfile -a "path=/etc/hosts line='192.168.1.1 myhost'"

# Replace a line
ansible all -m lineinfile -a "path=/etc/config regexp='^oldvalue' line='newvalue'"

# Remove a line
ansible web -m lineinfile -a "path=/etc/file regexp='^todelete' state=absent"
```

#### Q10: How do you download files from remote servers?

**Answer:**
```bash
ansible webservers -m fetch -a "src=/var/log/nginx/access.log dest=/tmp/logs/"
# Downloads logs from all webservers

# Without host subdirectories
ansible all -m fetch -a "src=/etc/hostname dest=/tmp/ flat=yes"
```

---

### Advanced Level

#### Q11: How do you run an ad-hoc command with extra variables?

**Answer:**
```bash
ansible all -m debug -a "msg={{ myvar }}" -e "myvar=Hello"
# Passes variable via -e flag

ansible servers -m copy -a "content='{{ content }}' dest=/tmp/file" -e "content='File content'"
```

#### Q12: How do you use ad-hoc commands in a dry-run mode?

**Answer:**
```bash
ansible all -m copy -a "src=/tmp/file dest=/tmp/file2" --check
# --check flag runs without making changes

ansible servers -m service -a "name=nginx state=started" --check
# Shows what would happen without doing it
```

#### Q13: How do you run ad-hoc commands in parallel with specific forks?

**Answer:**
```bash
ansible all -m apt -a "update_cache=yes" -b -f 10
# -f 10 means use 10 parallel connections
# Default is 5
```

#### Q14: How do you create users on multiple hosts with ad-hoc?

**Answer:**
```bash
ansible servers -m user -a "name=appuser state=present home=/home/appuser createhome=yes" -b
# Create user with home directory

# Add to group
ansible all -m user -a "name=appuser groups=sudo state=present" -b
```

#### Q15: How do you conditionally execute ad-hoc commands?

**Answer:**
```bash
# Check if file exists then copy
ansible servers -m shell -a "test -f /etc/nginx/nginx.conf && echo 'exists'"

# Or use stat module
ansible all -m stat -a "path=/etc/config"
# Then check the exists attribute
```

---

### Scenario-Based Questions

#### Q16: Your company needs to install security updates on 100 servers. How would you do it?

**Answer:**
```bash
# First, update package cache
ansible all -m apt -a "update_cache=yes" -b -f 20

# Then, upgrade packages
ansible all -m apt -a "upgrade=full" -b -f 20
# Use -f 20 for 20 parallel connections for speed

# Or in one command
ansible all -m apt -a "update_cache=yes upgrade=full" -b -f 20

# Verify with
ansible all -m command -a "apt update && apt list --upgradable" -b
```

#### Q17: You need to configure the same config file on 50 servers. How would you do it?

**Answer:**
```bash
# Option 1: Copy from central location
ansible servers -m copy -a "src=/templates/nginx.conf dest=/etc/nginx/nginx.conf backup=yes" -b

# Option 2: Use template if it has variables
ansible all -m template -a "src=/templates/config.j2 dest=/etc/app/config.conf" -b

# Option 3: Use lineinfile for modifications
ansible servers -m lineinfile -a "path=/etc/nginx/nginx.conf regexp='^worker_processes' line='worker_processes 8'" -b

# Verify with
ansible all -m command -a "grep 'worker_processes' /etc/nginx/nginx.conf" -b
```

#### Q18: How would you check if nginx is running on all web servers and restart if not?

**Answer:**
```bash
# Check status
ansible webservers -m shell -a "systemctl is-active nginx"

# Restart if not running
ansible webservers -m shell -a "systemctl is-active nginx || systemctl start nginx" -b

# Or use service module
ansible webservers -m service -a "name=nginx state=started enabled=yes" -b
# This ensures it's started and enabled on boot
```

#### Q19: You need to collect system information from all servers for documentation. How would you do it?

**Answer:**
```bash
# Get all system info
ansible all -m setup > /tmp/all_facts.txt

# Or specific information
ansible all -m setup -a "filter=ansible_hostname" 
ansible all -m setup -a "filter=ansible_processor_vcpus"
ansible all -m setup -a "filter=ansible_default_ipv4"
ansible all -m setup -a "filter=ansible_distribution"

# Get and format
ansible all -m shell -a "echo 'Host: '$(hostname)' OS: '$(uname -s)' RAM: '$(free -h | grep Mem)'" -b
```

#### Q20: How would you deploy a new version of an application to all servers?

**Answer:**
```bash
# Step 1: Stop application
ansible servers -m service -a "name=myapp state=stopped" -b

# Step 2: Backup current version
ansible servers -m shell -a "cp -r /opt/myapp /opt/myapp.backup" -b

# Step 3: Deploy new code
ansible servers -m synchronize -a "src=/local/app/ dest=/opt/myapp/"

# Step 4: Update permissions
ansible servers -m file -a "path=/opt/myapp owner=appuser group=appuser recurse=yes" -b

# Step 5: Start application
ansible servers -m service -a "name=myapp state=started" -b

# Step 6: Verify
ansible servers -m shell -a "curl http://localhost:8080/health" -b
```

---

## Troubleshooting

### Common Issues and Solutions

| Issue | Cause | Solution |
|-------|-------|----------|
| "Host not found" | Inventory issue | Check inventory file: `ansible-inventory -i hosts` |
| "Permission denied" | SSH key or user wrong | Use `-u username` or `-i keyfile` |
| Module not found | Wrong module name | Check module name: `ansible-doc module_name` |
| Command fails silently | Need shell features | Use `-m shell` instead of `-m command` |
| Timeout | Network issue | Increase timeout: `-T 30` |

### Debugging

```bash
# Verbose output
ansible all -m ping -v          # 1 level
ansible all -m ping -vv         # 2 levels
ansible all -m ping -vvv        # 3 levels

# Show inventory
ansible-inventory -i hosts --list

# Check module docs
ansible-doc ping
ansible-doc copy

# Dry run
ansible all -m copy -a "src=/tmp/f dest=/tmp/f2" --check

# Specific host
ansible 192.168.1.10 -m ping
```

---

## Quick Reference Summary

### All Commands at a Glance

```bash
# Connectivity
ansible all -m ping

# Execute
ansible all -m command -a "command"
ansible all -m shell -a "command | pipe"

# Files
ansible all -m copy -a "src=/local dest=/remote"
ansible all -m fetch -a "src=/remote dest=/local"
ansible all -m file -a "path=/path state=directory"
ansible all -m lineinfile -a "path=/file line='text'"

# Packages
ansible all -m apt -a "name=pkg state=present" -b
ansible all -m apt -a "name=pkg state=absent" -b

# Services
ansible all -m service -a "name=svc state=started" -b
ansible all -m service -a "name=svc enabled=yes" -b

# Users
ansible all -m user -a "name=user state=present" -b
ansible all -m group -a "name=group state=present" -b

# Info
ansible all -m setup
ansible all -m stat -a "path=/path"

# Sync
ansible all -m synchronize -a "src=/src dest=/dst"

# Options
-i inventory    # Inventory file
-u username     # SSH username
-b              # Use sudo
-K              # Ask sudo password
-e "var=val"    # Extra variables
-v              # Verbose
--check         # Dry run
-f 10           # Parallel forks
```

---

## Conclusion

Ad-hoc commands are powerful for:
- Quick testing and troubleshooting
- Batch operations on many hosts
- System administration tasks
- Gathering information

Remember:
- Use `command` for simple commands
- Use `shell` for pipes and redirects
- Use `-b` for sudo operations
- Use `--check` for testing
- Use `-v` for debugging

**Interview Ready Checklist:**
- ✅ Know basic syntax
- ✅ Understand common modules
- ✅ Know when to use command vs shell
- ✅ Can explain real-world scenarios
- ✅ Know how to use become/sudo
- ✅ Can troubleshoot issues

**Happy ad-hoc commanding! 🚀**
