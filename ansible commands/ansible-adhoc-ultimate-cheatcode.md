# ANSIBLE AD-HOC COMMANDS: ULTIMATE INTERVIEW-READY CHEAT CODE

## TABLE OF CONTENTS
1. [One-Minute Quick Start](#one-minute-quick-start)
2. [All 18 Modules (Copy-Paste Ready)](#all-18-modules-copy-paste-ready)
3. [Options & Flags Explained](#options--flags-explained)
4. [Real Interview Scenarios](#real-interview-scenarios)
5. [Common Command Patterns](#common-command-patterns)
6. [Interview Q&A (20 Questions)](#interview-qa-20-questions)
7. [Troubleshooting Quick Fix](#troubleshooting-quick-fix)

---

## ONE-MINUTE QUICK START

### If you have 60 seconds, memorize these:

```bash
# BASIC SYNTAX
ansible <hosts> -m <module> -a <arguments>

# 5 MOST IMPORTANT COMMANDS:

# 1. Test connectivity
ansible all -m ping

# 2. Install package (with sudo)
ansible all -m apt -a "name=nginx state=present" -b

# 3. Start service (with sudo)
ansible all -m service -a "name=nginx state=started" -b

# 4. Copy file
ansible all -m copy -a "src=/tmp/file dest=/tmp/file2"

# 5. Run command
ansible all -m shell -a "command_here | with_pipes"

# DONE! You can handle 80% of real tasks!
```

---

## ALL 18 MODULES (Copy-Paste Ready)

### MODULE 1: PING (Test Connectivity)
```bash
# Syntax
ansible <hosts> -m ping

# Examples - Interview Ready
ansible all -m ping                                # All hosts
ansible webservers -m ping                         # Group
ansible localhost -m ping                          # Local
ansible 192.168.1.10 -m ping                       # Specific host
ansible all -m ping -v                             # Verbose
ansible "webservers[0]" -m ping                    # First host in group

# Interview Answer: "Used to verify connectivity and that Ansible can reach the hosts"
```

---

### MODULE 2: COMMAND (Run Simple Commands - No Shell Features)
```bash
# Syntax
ansible <hosts> -m command -a "<command>"
ansible <hosts> -a "<command>"                     # -m command is default

# Examples - Interview Ready
ansible all -m command -a "whoami"                 # Who am I?
ansible all -a "date"                              # Get date
ansible servers -a "hostname"                      # Get hostname
ansible web -a "ls -la /var/www"                   # List files
ansible all -a "uname -a"                          # System info
ansible servers -a "df -h"                         # Disk space
ansible all -a "free -m"                           # Memory info
ansible web -a "ps aux"                            # Process list
ansible servers -a "netstat -tlnp"                 # Network info
ansible all -a "cat /etc/os-release"               # OS version

# When to use: Simple commands, no pipes, no redirects
# Interview Answer: "Use for straightforward commands without shell features like pipes or redirects"
```

---

### MODULE 3: SHELL (Run Commands WITH Shell Features)
```bash
# Syntax
ansible <hosts> -m shell -a "<command>"

# Examples - Interview Ready
ansible all -m shell -a "ps aux | grep nginx"     # Pipe
ansible servers -m shell -a "cd /var/www && ls"   # Multiple commands
ansible web -m shell -a "echo $USER"              # Variables
ansible all -m shell -a "ls -la > /tmp/list.txt"  # Redirect
ansible servers -m shell -a "if [ -f /etc/hosts ]; then echo 'exists'; fi"  # If statement
ansible web -m shell -a "for i in {1..3}; do echo $i; done"  # Loop
ansible all -m shell -a "command1; command2; command3"  # Multiple
ansible servers -m shell -a "curl http://localhost:8080 || echo 'down'"  # OR operator

# When to use: Pipes, redirects, variables, complex logic
# Interview Answer: "Use when you need shell features like pipes (|), redirects (>), AND (&&), OR (||), variables ($VAR)"
```

---

### MODULE 4: COPY (Copy Files to Hosts)
```bash
# Syntax
ansible <hosts> -m copy -a "src=<source> dest=<destination>"

# Examples - Interview Ready
ansible webservers -m copy -a "src=/tmp/index.html dest=/var/www/html/"
ansible servers -m copy -a "src=/local/file dest=/remote/file owner=root group=root mode=0644"
ansible web -m copy -a "src=/config/nginx.conf dest=/etc/nginx/nginx.conf backup=yes"
ansible all -m copy -a "content='Hello World' dest=/tmp/hello.txt"
ansible servers -m copy -a "src=/local/dir/ dest=/remote/dir/"
ansible localhost -m copy -a "src=/etc/passwd dest=/backup/"

# Interview Answer: "Copy files from control node to remote hosts. Use backup=yes to save original"
```

---

### MODULE 5: FETCH (Download Files from Hosts)
```bash
# Syntax
ansible <hosts> -m fetch -a "src=<remote_path> dest=<local_path>"

# Examples - Interview Ready
ansible webservers -m fetch -a "src=/var/log/nginx/access.log dest=/backup/logs/"
ansible all -m fetch -a "src=/etc/hostname dest=/tmp/hostnames/ flat=yes"
ansible servers -m fetch -a "src=/var/www dest=/backup/html/"
ansible web -m fetch -a "src=/app/logs/error.log dest=/local/logs/"

# Interview Answer: "Download files from remote hosts to control node. flat=yes prevents host subdirectories"
```

---

### MODULE 6: FILE (Manage Files and Directories)
```bash
# Syntax
ansible <hosts> -m file -a "path=<path> state=<state>"

# Examples - Interview Ready
# CREATE DIRECTORY
ansible servers -m file -a "path=/var/www/html state=directory mode=0755"
ansible all -m file -a "path=/opt/app state=directory owner=appuser group=appuser"

# CREATE EMPTY FILE
ansible servers -m file -a "path=/tmp/testfile state=touch"
ansible all -m file -a "path=/tmp/file mode=0644 state=touch"

# CHANGE PERMISSIONS
ansible webservers -m file -a "path=/var/www/html mode=0755"
ansible servers -m file -a "path=/etc/app/config.conf mode=0600"

# CHANGE OWNER/GROUP
ansible all -m file -a "path=/var/www owner=www-data group=www-data"
ansible servers -m file -a "path=/opt/app recurse=yes owner=appuser group=appuser"

# CREATE SYMLINK
ansible servers -m file -a "src=/var/www/current dest=/var/www/active state=link"
ansible all -m file -a "src=/opt/java dest=/usr/bin/java state=link"

# DELETE FILE
ansible servers -m file -a "path=/tmp/oldfile state=absent"

# DELETE DIRECTORY
ansible all -m file -a "path=/tmp/olddir state=absent"

# Interview Answer: "Manage file properties: create, delete, change permissions, ownership, create symlinks"
```

---

### MODULE 7: APT (Install Packages - Debian/Ubuntu)
```bash
# Syntax
ansible <hosts> -m apt -a "name=<package> state=<state>"

# Examples - Interview Ready
# INSTALL SINGLE PACKAGE
ansible all -m apt -a "name=nginx state=present" -b
ansible webservers -m apt -a "name=curl state=present" -b

# INSTALL MULTIPLE PACKAGES
ansible servers -m apt -a "name=vim,git,curl,wget state=present" -b
ansible all -m apt -a "name=build-essential,python3-dev state=present" -b

# UPDATE TO LATEST
ansible web -m apt -a "name=nginx state=latest" -b

# REMOVE PACKAGE
ansible servers -m apt -a "name=apache2 state=absent" -b

# UPDATE CACHE BEFORE INSTALL
ansible all -m apt -a "name=nginx state=present update_cache=yes" -b
ansible servers -m apt -a "update_cache=yes" -b

# FULL UPGRADE
ansible all -m apt -a "upgrade=full update_cache=yes" -b

# Interview Answer: "APT is for Debian/Ubuntu. YUM for RedHat/CentOS. Use state=present to install, state=absent to remove, state=latest to upgrade"
```

---

### MODULE 8: YUM (Install Packages - RedHat/CentOS)
```bash
# Syntax
ansible <hosts> -m yum -a "name=<package> state=<state>"

# Examples - Interview Ready
ansible servers -m yum -a "name=httpd state=present" -b
ansible all -m yum -a "name=vim,git,curl state=present" -b
ansible redhat_servers -m yum -a "name=httpd state=absent" -b
ansible web -m yum -a "name=httpd state=latest" -b

# Interview Answer: "YUM is for RedHat/CentOS systems. Similar to APT but for RHEL-based distros"
```

---

### MODULE 9: SERVICE (Start/Stop/Restart Services)
```bash
# Syntax
ansible <hosts> -m service -a "name=<service> state=<state>"

# Examples - Interview Ready
# START SERVICE
ansible webservers -m service -a "name=nginx state=started" -b
ansible servers -m service -a "name=mysql state=started" -b

# STOP SERVICE
ansible all -m service -a "name=nginx state=stopped" -b

# RESTART SERVICE
ansible web -m service -a "name=nginx state=restarted" -b

# RELOAD SERVICE (without full restart)
ansible servers -m service -a "name=nginx state=reloaded" -b

# ENABLE ON BOOT
ansible all -m service -a "name=nginx enabled=yes" -b

# DISABLE ON BOOT
ansible servers -m service -a "name=nginx enabled=no" -b

# START AND ENABLE
ansible webservers -m service -a "name=nginx state=started enabled=yes" -b

# RESTART AND ENABLE
ansible all -m service -a "name=nginx state=restarted enabled=yes" -b

# Interview Answer: "Control services. state can be: started, stopped, restarted, reloaded. enabled=yes for boot"
```

---

### MODULE 10: LINEINFILE (Edit Text Files)
```bash
# Syntax
ansible <hosts> -m lineinfile -a "path=<file> regexp=<pattern> line=<newline>"

# Examples - Interview Ready
# ADD LINE (if not exists)
ansible servers -m lineinfile -a "path=/etc/hosts line='192.168.1.1 myhost'"

# REPLACE LINE MATCHING PATTERN
ansible all -m lineinfile -a "path=/etc/nginx/nginx.conf regexp='^worker_processes' line='worker_processes 8'"
ansible web -m lineinfile -a "path=/etc/config regexp='^timeout' line='timeout=300'"

# REMOVE LINE
ansible servers -m lineinfile -a "path=/etc/file regexp='^todelete' state=absent"

# ADD LINE BEFORE PATTERN
ansible all -m lineinfile -a "path=/etc/file line='newline' insertbefore='^BEFORE_THIS'"

# ADD LINE AFTER PATTERN
ansible web -m lineinfile -a "path=/etc/file line='newline' insertafter='^AFTER_THIS'"

# CREATE FILE IF NOT EXISTS
ansible servers -m lineinfile -a "path=/etc/newfile line='content' create=yes"

# MULTIPLE CHANGES (use backrefs)
ansible all -m lineinfile -a "path=/etc/config regexp='^old(.*)$' line='new\\1' backrefs=yes"

# Interview Answer: "Modify text files. Use regexp to find lines, replace or remove them. Add before/after specific patterns"
```

---

### MODULE 11: USER (Create/Modify Users)
```bash
# Syntax
ansible <hosts> -m user -a "name=<username> state=<state>"

# Examples - Interview Ready
# CREATE USER
ansible servers -m user -a "name=appuser state=present" -b
ansible all -m user -a "name=devuser state=present home=/home/devuser createhome=yes" -b

# CREATE WITH SPECIFIC UID
ansible servers -m user -a "name=appuser uid=1001 state=present" -b

# ADD USER TO GROUPS
ansible all -m user -a "name=appuser groups=sudo,docker state=present" -b

# SET USER SHELL
ansible web -m user -a "name=appuser shell=/bin/bash state=present" -b

# DISABLE LOGIN
ansible servers -m user -a "name=appuser shell=/usr/sbin/nologin state=present" -b

# SET PASSWORD (hashed)
ansible all -m user -a "name=appuser password='{{ password | password_hash }}' state=present" -b

# REMOVE USER
ansible servers -m user -a "name=olduser state=absent" -b

# REMOVE USER AND HOME DIRECTORY
ansible all -m user -a "name=olduser state=absent remove=yes" -b

# Interview Answer: "Create/modify users. state=present creates, state=absent removes. Can add to groups, set shell, set home"
```

---

### MODULE 12: GROUP (Create/Modify Groups)
```bash
# Syntax
ansible <hosts> -m group -a "name=<groupname> state=<state>"

# Examples - Interview Ready
# CREATE GROUP
ansible servers -m group -a "name=appgroup state=present" -b

# CREATE WITH GID
ansible all -m group -a "name=appgroup gid=1001 state=present" -b

# DELETE GROUP
ansible web -m group -a "name=oldgroup state=absent" -b

# Interview Answer: "Create or delete groups. Can specify GID for consistency"
```

---

### MODULE 13: STAT (Get File Information)
```bash
# Syntax
ansible <hosts> -m stat -a "path=<filepath>"

# Examples - Interview Ready
# GET FILE INFO
ansible all -m stat -a "path=/etc/passwd"
ansible servers -m stat -a "path=/var/www"
ansible web -m stat -a "path=/etc/nginx/nginx.conf"

# RETURNS: exists, isdir, isfile, islink, size, mode, owner, group, etc.

# Interview Answer: "Get file attributes. Returns: exists (true/false), isdir, isfile, size, mode, owner, group, etc."
```

---

### MODULE 14: SETUP (Gather System Facts)
```bash
# Syntax
ansible <hosts> -m setup
ansible <hosts> -m setup -a "filter=<pattern>"

# Examples - Interview Ready
# ALL FACTS
ansible all -m setup                                           # Gets everything!

# SPECIFIC FACT
ansible servers -m setup -a "filter=ansible_os_family"        # OS type
ansible all -m setup -a "filter=ansible_distribution"         # Distribution name
ansible web -m setup -a "filter=ansible_processor_vcpus"      # CPU count
ansible servers -m setup -a "filter=ansible_memtotal_mb"      # RAM

# NETWORK INFO
ansible all -m setup -a "filter=ansible_default_ipv4"         # IP address
ansible servers -m setup -a "filter=ansible_hostname"         # Hostname
ansible web -m setup -a "filter=ansible_fqdn"                 # FQDN

# STORAGE INFO
ansible all -m setup -a "filter=ansible_mounts"               # Mount points
ansible servers -m setup -a "filter=ansible_devices"          # Devices

# PATTERN MATCHING
ansible all -m setup -a "filter=ansible_processor*"           # All processor info
ansible web -m setup -a "filter=ansible_*_ipv4"               # All IP info

# Interview Answer: "Gathers system facts. Use filter for specific info. Returns: OS, IP, CPU, memory, disks, etc."
```

---

### MODULE 15: TEMPLATE (Create Files from Jinja2 Templates)
```bash
# Syntax
ansible <hosts> -m template -a "src=<template> dest=<destination>"

# Examples - Interview Ready
ansible webservers -m template -a "src=/tmp/nginx.conf.j2 dest=/etc/nginx/nginx.conf"
ansible servers -m template -a "src=app.config.j2 dest=/etc/app/config.conf owner=appuser"
ansible all -m template -a "src=hosts.j2 dest=/etc/hosts backup=yes"

# Interview Answer: "Create config files from Jinja2 templates with variables. Similar to copy but processes variables"
```

---

### MODULE 16: SYNCHRONIZE (Sync Directories - Uses rsync)
```bash
# Syntax
ansible <hosts> -m synchronize -a "src=<source> dest=<destination>"

# Examples - Interview Ready
# PUSH (control node to remote)
ansible webservers -m synchronize -a "src=/local/html dest=/var/www/html"
ansible servers -m synchronize -a "src=/app/ dest=/opt/app/"

# PULL (remote to control node)
ansible servers -m synchronize -a "src=/var/log dest=/backup/logs mode=pull"
ansible all -m synchronize -a "src=/app/data dest=/backup/data mode=pull"

# WITH DELETE (remove files not in source)
ansible web -m synchronize -a "src=/source dest=/dest delete=yes"

# Interview Answer: "Sync directories using rsync. mode=push (default) or pull. delete=yes removes extra files"
```

---

### MODULE 17: DEBUG (Print Messages)
```bash
# Syntax
ansible <hosts> -m debug -a "msg=<message>"

# Examples - Interview Ready
ansible all -m debug -a "msg='Hello World'"
ansible servers -m debug -a "msg='Server: {{ inventory_hostname }}'"
ansible web -m debug -a "var=ansible_os_family"

# Interview Answer: "Print messages and variables for debugging. Used in ad-hoc and playbooks"
```

---

### MODULE 18: ASSERT (Test Assertions)
```bash
# Syntax
ansible <hosts> -m assert -a "that=<condition>"

# Examples - Interview Ready
ansible all -m assert -a "that='value' == 'value'"
ansible servers -m assert -a "that=1 == 1"

# Interview Answer: "Assert conditions are true. Used for validation in playbooks"
```

---

## OPTIONS & FLAGS EXPLAINED

### Host Specification
```bash
-i <inventory>           # Inventory file
-i <host>,               # Specific host
ansible all              # All hosts
ansible webservers       # Group
ansible localhost        # Local machine
ansible "web[0]"         # First host in group
```

### Module Options
```bash
-m <module>              # Module name
-a <arguments>           # Module arguments
# Example: -m copy -a "src=/tmp/f dest=/tmp/f2"
```

### Connection Options
```bash
-u <username>            # SSH username
-i <key_file>            # SSH key
-k                       # Ask for SSH password
-T <timeout>             # Connection timeout
-f <forks>               # Parallel connections (default 5)
```

### Privilege Escalation
```bash
-b                       # Use become (sudo)
-K                       # Ask for become password
-b -u <user>             # Become as different user
```

### Variable Options
```bash
-e <variables>           # Extra variables
-e "var=value"           # Single variable
-e "var1=val1 var2=val2" # Multiple
-e @vars.json            # From file
```

### Output Options
```bash
-v                       # Verbose (show more)
-vv                      # More verbose
-vvv                     # Very verbose (show everything)
--diff                   # Show differences
-o                       # One-line summary
```

### Dry Run & Testing
```bash
--check                  # Dry run (don't make changes)
--syntax-check           # Check playbook syntax
--step                   # Confirm before each task
--start-at-task <name>   # Start at specific task
```

---

## REAL INTERVIEW SCENARIOS

### SCENARIO 1: Check All Servers Are Reachable
```bash
QUESTION: "How would you verify all your servers are up and Ansible can connect?"
ANSWER:   "Use ping module to test connectivity"
COMMAND:  ansible all -m ping
OUTPUT:   Each host shows "SUCCESS => { "ping": "pong" }"
```

### SCENARIO 2: Install nginx on All Web Servers
```bash
QUESTION: "How would you install nginx package on 50 web servers?"
ANSWER:   "Use apt module with sudo privilege"
COMMAND:  ansible webservers -m apt -a "name=nginx state=present update_cache=yes" -b
VERIFY:   ansible webservers -m shell -a "nginx -v"
```

### SCENARIO 3: Update Hostname on Multiple Servers
```bash
QUESTION: "How would you change hostname on all servers in a group?"
ANSWER:   "Use lineinfile to edit /etc/hostname"
COMMAND:  ansible servers -m lineinfile -a "path=/etc/hostname regexp='^.*' line='newhostname'" -b
VERIFY:   ansible servers -m command -a "hostname"
```

### SCENARIO 4: Deploy Application Code
```bash
QUESTION: "How would you deploy code to web servers?"
ANSWER:   "Use synchronize module for faster sync using rsync"
COMMAND:  ansible webservers -m synchronize -a "src=/local/app/ dest=/var/www/app/"
VERIFY:   ansible webservers -m shell -a "ls -la /var/www/app"
```

### SCENARIO 5: Collect System Information
```bash
QUESTION: "How would you gather CPU, RAM, OS info from all servers?"
ANSWER:   "Use setup module to gather facts"
COMMAND:  ansible all -m setup
SPECIFIC: ansible all -m setup -a "filter=ansible_processor_vcpus"
          ansible all -m setup -a "filter=ansible_memtotal_mb"
          ansible all -m setup -a "filter=ansible_os_family"
```

### SCENARIO 6: Download Logs for Analysis
```bash
QUESTION: "How would you collect nginx logs from 100 web servers?"
ANSWER:   "Use fetch module to download files"
COMMAND:  ansible webservers -m fetch -a "src=/var/log/nginx/access.log dest=/backup/nginx_logs/ flat=yes"
RESULT:   Logs downloaded to /backup/nginx_logs/ with flat=yes preventing host subdirectories
```

### SCENARIO 7: Add User to All Servers
```bash
QUESTION: "How would you create a new user 'deploy' on all servers with sudo access?"
ANSWER:   "Use user module to create user, then add to group"
COMMAND1: ansible all -m user -a "name=deploy state=present home=/home/deploy createhome=yes" -b
COMMAND2: ansible all -m user -a "name=deploy groups=sudo state=present" -b
VERIFY:   ansible all -m shell -a "id deploy" -b
```

### SCENARIO 8: Modify Configuration Files
```bash
QUESTION: "How would you update /etc/nginx/nginx.conf on 30 servers?"
ANSWER:   "Use copy module to deploy file with backup"
COMMAND:  ansible webservers -m copy -a "src=/local/nginx.conf dest=/etc/nginx/nginx.conf backup=yes" -b
VERIFY:   ansible webservers -m shell -a "nginx -t" -b
```

### SCENARIO 9: Restart Service If Changes Made
```bash
QUESTION: "How would you restart nginx only if config changes were needed?"
ANSWER:   "Use shell to check timestamp, then restart if newer"
COMMAND:  ansible webservers -m shell -a "[ /etc/nginx/nginx.conf -nt /etc/nginx/.config.checked ] && systemctl restart nginx && touch /etc/nginx/.config.checked" -b
```

### SCENARIO 10: Emergency - Stop All Services
```bash
QUESTION: "How would you quickly stop all services in an emergency?"
ANSWER:   "Use service module with state=stopped"
COMMAND:  ansible all -m service -a "name=nginx state=stopped" -b
COMMAND:  ansible all -m service -a "name=mysql state=stopped" -b
COMMAND:  ansible all -m service -a "name=redis state=stopped" -b
```

### SCENARIO 11: Parallel Installation (High Performance)
```bash
QUESTION: "How would you install updates on 1000 servers in parallel?"
ANSWER:   "Use -f flag to increase parallel forks"
COMMAND:  ansible all -m apt -a "upgrade=full update_cache=yes" -b -f 50
MEANING:  -f 50 means 50 hosts in parallel (default is 5)
```

### SCENARIO 12: Dry Run Before Making Changes
```bash
QUESTION: "How would you test changes before applying to production?"
ANSWER:   "Use --check flag for dry run"
COMMAND:  ansible servers -m service -a "name=nginx state=restarted" -b --check
RESULT:   Shows what would happen without actually doing it
```

### SCENARIO 13: Get Disk Space Information
```bash
QUESTION: "How would you check disk usage on all servers?"
ANSWER:   "Use shell module with df command"
COMMAND:  ansible all -m shell -a "df -h / | tail -1 | awk '{print $2, $3, $4}'"
RESULT:   Shows total, used, available disk space
```

### SCENARIO 14: Find and Remove Old Files
```bash
QUESTION: "How would you delete files older than 30 days in /tmp on all servers?"
ANSWER:   "Use shell module with find command"
COMMAND:  ansible all -m shell -a "find /tmp -type f -mtime +30 -delete" -b
VERIFY:   ansible all -m shell -a "find /tmp -type f -mtime +30"
```

### SCENARIO 15: Create Multiple Files with Content
```bash
QUESTION: "How would you create config files on all servers?"
ANSWER:   "Use copy module with content parameter"
COMMAND:  ansible servers -m copy -a "content='# Config file\nkey=value' dest=/etc/app/config.conf" -b
```

---

## COMMON COMMAND PATTERNS

### PATTERN 1: Install + Start + Enable Service
```bash
# Individual commands
ansible all -m apt -a "name=nginx state=present" -b
ansible all -m service -a "name=nginx state=started" -b
ansible all -m service -a "name=nginx enabled=yes" -b

# Or combined
ansible all -m service -a "name=nginx state=started enabled=yes" -b
```

### PATTERN 2: Copy + Verify + Restart
```bash
ansible servers -m copy -a "src=/local/config dest=/etc/app/config backup=yes" -b
ansible servers -m shell -a "/opt/app/validate-config" -b
ansible servers -m service -a "name=app state=restarted" -b
```

### PATTERN 3: Check Status, Then Fix
```bash
ansible webservers -m shell -a "systemctl is-active nginx || systemctl start nginx" -b
ansible servers -m shell -a "[ -d /var/www ] || mkdir -p /var/www" -b
```

### PATTERN 4: Backup, Then Replace
```bash
ansible servers -m shell -a "cp /etc/config /etc/config.backup" -b
ansible servers -m copy -a "src=/new/config dest=/etc/config" -b
```

### PATTERN 5: Create User + Add to Group + Set Permissions
```bash
ansible all -m user -a "name=appuser state=present" -b
ansible all -m user -a "name=appuser groups=sudo,docker state=present" -b
ansible all -m file -a "path=/opt/app owner=appuser group=appuser recurse=yes" -b
```

### PATTERN 6: Install Multiple Related Packages
```bash
ansible servers -m apt -a "name=vim,git,curl,wget,htop,tmux,python3-dev state=present" -b
```

### PATTERN 7: Gather Then Act Based on Info
```bash
ansible all -m setup -a "filter=ansible_os_family"
# Then decide which command to use based on output
ansible debian_servers -m apt -a "name=nginx state=present" -b
ansible rhel_servers -m yum -a "name=httpd state=present" -b
```

### PATTERN 8: Verbose Troubleshooting
```bash
ansible webservers -m service -a "name=nginx state=started" -b -vvv
# Shows every detail of what's happening
```

---

## INTERVIEW Q&A (20 QUESTIONS)

### Q1: What is an Ansible ad-hoc command?
**A:** A single command executed from CLI without a playbook. Used for quick, one-time tasks.

### Q2: What's the default module if -m is not specified?
**A:** The `command` module is default.

### Q3: When would you use `command` vs `shell`?
**A:** command for simple tasks, shell when you need pipes (|), redirects (>), or variables ($VAR).

### Q4: How do you run commands with sudo?
**A:** Use `-b` flag: `ansible servers -m service -a "name=nginx state=started" -b`

### Q5: What does `-K` flag do?
**A:** Asks for sudo/become password interactively.

### Q6: How do you target a specific group?
**A:** `ansible webservers -m ping` targets hosts in 'webservers' group.

### Q7: What's the `-f` flag used for?
**A:** `-f 20` increases parallel connections from default 5 to 20 for faster execution.

### Q8: How do you do a dry run without making changes?
**A:** Use `--check` flag: `ansible servers -m copy -a "src=/f dest=/f2" --check`

### Q9: How would you install nginx and start it?
**A:** 
```bash
ansible all -m apt -a "name=nginx state=present" -b
ansible all -m service -a "name=nginx state=started enabled=yes" -b
```

### Q10: What's the difference between `state=started` and `enabled=yes`?
**A:** started = run now, enabled = run on boot

### Q11: How do you copy a file with backup?
**A:** `ansible servers -m copy -a "src=/f dest=/f2 backup=yes"`

### Q12: How do you fetch files from remote hosts?
**A:** `ansible servers -m fetch -a "src=/var/log/app.log dest=/backup/"`

### Q13: What does `flat=yes` do in fetch?
**A:** Prevents creating host subdirectories in destination.

### Q14: How do you gather system facts?
**A:** `ansible all -m setup`

### Q15: How would you add a line to /etc/hosts on multiple servers?
**A:** `ansible servers -m lineinfile -a "path=/etc/hosts line='10.0.0.1 host'"`

### Q16: How do you delete a user?
**A:** `ansible all -m user -a "name=user state=absent remove=yes" -b`

### Q17: How would you create 100 directories?
**A:** `ansible servers -m file -a "path=/opt/app{{item}} state=directory" --limit "servers[0:99]"`

### Q18: What's the difference between synchronize and copy?
**A:** synchronize uses rsync (faster for large files), copy is simpler for small files.

### Q19: How do you pass variables to ad-hoc commands?
**A:** `ansible all -m debug -a "msg={{ var }}" -e "var=Hello"`

### Q20: When should you use ad-hoc vs playbooks?
**A:** Ad-hoc for quick tasks, playbooks for complex multi-step workflows that need to be repeatable.

---

## TROUBLESHOOTING QUICK FIX

### Problem: "Host not found"
```bash
FIX: Check inventory
ansible-inventory -i hosts --list
```

### Problem: "Permission denied"
```bash
FIX: Use correct user and key
ansible all -m ping -u ubuntu -i /path/to/key.pem
```

### Problem: "Module not found"
```bash
FIX: Check module name
ansible-doc ping
```

### Problem: "Pipe doesn't work"
```bash
WRONG: ansible all -m command -a "ps aux | grep nginx"
RIGHT: ansible all -m shell -a "ps aux | grep nginx"
```

### Problem: "Command takes too long"
```bash
FIX: Increase parallel
ansible all -m apt -a "update_cache=yes" -b -f 50
```

### Problem: "Need to see what it will do"
```bash
FIX: Use --check
ansible servers -m service -a "name=nginx state=restarted" --check
```

---

## FINAL INTERVIEW TIPS

### Must Know These 10:
1. `ansible all -m ping` - Test connectivity
2. `ansible all -m apt -a "name=pkg state=present" -b` - Install
3. `ansible all -m service -a "name=svc state=started" -b` - Start
4. `ansible all -m copy -a "src=/l dest=/r"` - Copy
5. `ansible all -m shell -a "cmd | pipe"` - Run command
6. `ansible all -m lineinfile -a "path=/f regexp='' line=''"` - Edit
7. `ansible all -m user -a "name=u state=present" -b` - Create user
8. `ansible all -m setup -a "filter=filter"` - Get facts
9. `ansible servers -m fetch -a "src=/r dest=/l"` - Download
10. `ansible all -m command -a "cmd" --check` - Dry run

### Common Options:
- `-b` = sudo
- `-K` = ask password
- `-e "var=val"` = variable
- `-v` = verbose
- `--check` = dry run
- `-f 20` = parallel

### Interview Success Pattern:
1. Explain the scenario
2. Say which module to use
3. Give the command
4. Explain the flags
5. Say how to verify

**You're now INTERVIEW READY! 🚀**

---

## BONUS: One-Liner Reference (Copy-Paste)

```bash
# TEST
ansible all -m ping

# INSTALL
ansible all -m apt -a "name=nginx state=present" -b

# START
ansible all -m service -a "name=nginx state=started enabled=yes" -b

# COPY
ansible webservers -m copy -a "src=/local dest=/remote backup=yes" -b

# EDIT
ansible servers -m lineinfile -a "path=/etc/file regexp='^old' line='new'"

# CREATE USER
ansible all -m user -a "name=user state=present home=/home/user createhome=yes" -b

# GET INFO
ansible all -m setup -a "filter=ansible_os_family"

# DOWNLOAD
ansible servers -m fetch -a "src=/var/log dest=/backup/ flat=yes"

# SHELL COMMAND
ansible all -m shell -a "ps aux | grep nginx | wc -l"

# DRY RUN
ansible servers -m service -a "name=nginx state=restarted" --check -b
```

---

**Print this. Study it. Own your interview! 💪**
