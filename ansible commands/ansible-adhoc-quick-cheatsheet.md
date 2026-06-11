# Ansible Ad-Hoc Commands: Quick Cheat Sheet

## What Are Ad-Hoc Commands?

```
Ad-hoc = Single command, no playbook
Perfect for: Quick tasks, testing, troubleshooting
```

## Basic Syntax

```bash
ansible <hosts> -m <module> -a <arguments>

Examples:
├─ ansible all -m ping
├─ ansible webservers -m service -a "name=nginx state=started"
└─ ansible localhost -m copy -a "src=/tmp/f dest=/tmp/f2"
```

---

## All 18 Essential Modules (With Examples)

### 1. PING - Test Connectivity
```bash
ansible all -m ping                           # Test all hosts
ansible webservers -m ping                    # Test group
```

### 2. COMMAND - Run Command (No Shell)
```bash
ansible all -m command -a "whoami"
ansible all -a "ls -la /tmp"                 # -m command is default
ansible servers -m command -a "uname -a"
```

### 3. SHELL - Run Command (With Shell Features)
```bash
ansible all -m shell -a "ps aux | grep nginx"     # Pipes work
ansible servers -m shell -a "cd /var && ls"       # && works
ansible web -m shell -a "echo $USER"              # Variables work
```

### 4. COPY - Copy Files
```bash
ansible webservers -m copy -a "src=/tmp/f dest=/var/www/"
ansible servers -m copy -a "src=/file dest=/dest owner=root group=root mode=0644"
ansible all -m copy -a "content='Hello' dest=/tmp/file.txt"
```

### 5. FETCH - Download Files
```bash
ansible webservers -m fetch -a "src=/var/log/nginx/access.log dest=/backup/"
ansible servers -m fetch -a "src=/etc/hostname dest=/tmp/ flat=yes"
```

### 6. FILE - Manage Files/Dirs
```bash
ansible servers -m file -a "path=/tmp/dir state=directory mode=0755"
ansible all -m file -a "path=/tmp/file state=touch"
ansible web -m file -a "path=/var/www mode=0755"
ansible servers -m file -a "path=/tmp/file state=absent"
ansible all -m file -a "src=/actual dest=/link state=link"
```

### 7. APT - Install Packages (Debian/Ubuntu)
```bash
ansible all -m apt -a "name=nginx state=present" -b
ansible servers -m apt -a "name=vim,curl,git state=present" -b
ansible web -m apt -a "name=nginx state=absent" -b
ansible all -m apt -a "update_cache=yes" -b
```

### 8. YUM - Install Packages (RedHat/CentOS)
```bash
ansible servers -m yum -a "name=httpd state=present" -b
ansible all -m yum -a "name=vim,curl state=present" -b
```

### 9. SERVICE - Manage Services
```bash
ansible webservers -m service -a "name=nginx state=started" -b
ansible all -m service -a "name=nginx state=stopped" -b
ansible servers -m service -a "name=nginx state=restarted" -b
ansible web -m service -a "name=nginx enabled=yes" -b
ansible servers -m service -a "name=nginx state=started enabled=yes" -b
```

### 10. LINEINFILE - Edit Text Files
```bash
ansible servers -m lineinfile -a "path=/etc/hosts line='192.168.1.1 myhost'"
ansible all -m lineinfile -a "path=/etc/config regexp='^old' line='new'"
ansible web -m lineinfile -a "path=/etc/file regexp='^todelete' state=absent"
ansible servers -m lineinfile -a "path=/file line='text' insertafter='pattern'"
```

### 11. USER - Manage Users
```bash
ansible servers -m user -a "name=appuser state=present" -b
ansible all -m user -a "name=user home=/home/user createhome=yes state=present" -b
ansible web -m user -a "name=user groups=sudo state=present" -b
ansible servers -m user -a "name=olduser state=absent remove=yes" -b
```

### 12. GROUP - Manage Groups
```bash
ansible servers -m group -a "name=appgroup state=present" -b
ansible all -m group -a "name=group gid=1001 state=present" -b
ansible web -m group -a "name=oldgroup state=absent" -b
```

### 13. STAT - Get File Info
```bash
ansible all -m stat -a "path=/etc/passwd"
ansible servers -m stat -a "path=/var/www"
# Returns: exists, isdir, isfile, size, mode, owner, group, etc.
```

### 14. SETUP - Gather Facts
```bash
ansible all -m setup                                        # All facts
ansible servers -m setup -a "filter=ansible_os_family"     # Specific
ansible all -m setup -a "filter=ansible_processor*"        # Pattern
ansible web -m setup -a "filter=ansible_default_ipv4"      # IP info
```

### 15. TEMPLATE - Create from Template
```bash
ansible webservers -m template -a "src=/tmp/nginx.j2 dest=/etc/nginx/nginx.conf"
ansible servers -m template -a "src=app.conf.j2 dest=/etc/app/config.conf"
```

### 16. SYNCHRONIZE - Sync Directories
```bash
ansible webservers -m synchronize -a "src=/local/html dest=/var/www/html"
ansible servers -m synchronize -a "src=/var/log dest=/backup/logs mode=pull"
ansible all -m synchronize -a "src=/source dest=/dest delete=yes"
```

### 17. DEBUG - Print Messages
```bash
ansible all -m debug -a "msg='Hello World'"
ansible servers -m debug -a "var=ansible_os_family"
```

### 18. ASSERT - Check Conditions
```bash
ansible all -m assert -a "that='value' == 'value'"
```

---

## Most Used Commands (Quick List)

```bash
# Test connectivity
ansible all -m ping

# Install package
ansible all -m apt -a "name=nginx state=present" -b

# Start service
ansible servers -m service -a "name=nginx state=started" -b

# Copy file
ansible webservers -m copy -a "src=/tmp/f dest=/var/www/"

# Run command
ansible all -m command -a "whoami"

# Run with shell features
ansible all -m shell -a "ps aux | grep nginx"

# Get file info
ansible all -m stat -a "path=/etc/passwd"

# Get system facts
ansible all -m setup -a "filter=ansible_os_family"

# Edit file
ansible servers -m lineinfile -a "path=/etc/hosts line='10.0.0.1 host'"

# Create user
ansible all -m user -a "name=user state=present" -b

# Create directory
ansible servers -m file -a "path=/tmp/dir state=directory mode=0755"

# Restart service
ansible web -m service -a "name=nginx state=restarted" -b

# Download file
ansible servers -m fetch -a "src=/var/log/app.log dest=/backup/"

# Sync directory
ansible webservers -m synchronize -a "src=/local dest=/remote"
```

---

## Common Options

```bash
-i <inventory>      # Inventory file
-m <module>         # Module to use
-a <arguments>      # Module arguments
-u <user>           # SSH username
-b                  # Use become (sudo)
-K                  # Ask for become password
-e <vars>           # Extra variables
-v                  # Verbose (show details)
-vv                 # More verbose
-vvv                # Very verbose
-f <n>              # Number of parallel forks
--check             # Dry run (don't make changes)
--diff              # Show differences
-T <timeout>        # Connection timeout
```

---

## Useful Command Combinations

```bash
# WITH SUDO
ansible servers -m service -a "name=nginx state=started" -b
ansible all -m apt -a "name=pkg state=present" -b -K    # Ask password

# WITH USERNAME
ansible all -m ping -u ubuntu
ansible servers -m command -a "whoami" -u root

# DRY RUN (Test)
ansible all -m copy -a "src=/tmp/f dest=/tmp/f2" --check

# VERBOSE
ansible servers -m service -a "name=nginx state=started" -vvv

# EXTRA VARIABLES
ansible all -m debug -a "msg={{ var }}" -e "var=Hello"

# PARALLEL
ansible all -m apt -a "update_cache=yes" -b -f 20        # 20 parallel

# SPECIFIC HOST
ansible 192.168.1.10 -m ping
ansible "host[0]" -m ping
```

---

## COMMAND vs SHELL Decision

```
Use COMMAND when:
  ├─ No pipes needed
  ├─ No redirects
  ├─ No variables
  └─ Example: ls -la /tmp

Use SHELL when:
  ├─ Pipes needed (|)
  ├─ Redirects needed (>, >>)
  ├─ Variables needed ($USER)
  └─ Example: ps aux | grep nginx > output.txt
```

---

## Real-World Scenarios

### Install nginx on web servers
```bash
ansible webservers -m apt -a "name=nginx state=present update_cache=yes" -b
```

### Start nginx on all servers
```bash
ansible all -m service -a "name=nginx state=started enabled=yes" -b
```

### Check if nginx is running
```bash
ansible webservers -m shell -a "systemctl is-active nginx"
```

### Add line to hosts file
```bash
ansible servers -m lineinfile -a "path=/etc/hosts line='10.0.0.1 myhost'"
```

### Copy nginx config to all web servers
```bash
ansible webservers -m copy -a "src=/tmp/nginx.conf dest=/etc/nginx/nginx.conf backup=yes" -b
```

### Get OS family of all hosts
```bash
ansible all -m setup -a "filter=ansible_os_family"
```

### Create user on all servers
```bash
ansible all -m user -a "name=appuser state=present home=/home/appuser createhome=yes" -b
```

### Install multiple packages
```bash
ansible all -m apt -a "name=vim,curl,git,wget state=present" -b
```

### Collect logs from servers
```bash
ansible webservers -m fetch -a "src=/var/log/nginx/access.log dest=/backup/logs/ flat=yes"
```

### Deploy application
```bash
ansible servers -m synchronize -a "src=/local/app/ dest=/opt/app/"
```

---

## Interview Tips

### Know These Commands:
✓ ping - Test connectivity  
✓ command - Run simple commands  
✓ shell - Run commands with pipes  
✓ copy - Copy files  
✓ apt/yum - Install packages  
✓ service - Manage services  
✓ user - Create users  
✓ lineinfile - Edit files  
✓ setup - Get facts  
✓ fetch - Download files  

### Key Points to Remember:
✓ Basic syntax: `ansible <hosts> -m <module> -a <args>`  
✓ Use `command` for simple, use `shell` for pipes  
✓ Use `-b` for sudo operations  
✓ Use `-K` for password prompt  
✓ Use `--check` to test without changes  
✓ Default module is `command`  
✓ Use `-v` for debugging  
✓ Can target specific hosts or groups  

### Common Scenarios to Practice:
✓ Install packages on multiple servers  
✓ Start/stop services  
✓ Copy config files  
✓ Create users and groups  
✓ Edit configuration files  
✓ Get system information  
✓ Download logs  
✓ Deploy applications  

---

## Quick Test Commands

```bash
# Test your ansible setup
ansible all -m ping

# See all hosts
ansible-inventory -i hosts --list

# Show available modules
ansible-doc -l

# Get help on module
ansible-doc ping

# Dry run (no changes)
ansible all -m command -a "date" --check

# Verbose output
ansible all -m ping -vvv

# Specific host file
ansible all -i /path/to/hosts -m ping
```

---

## Summary: From No Ad-Hoc to Interview Ready

**Know These 5:**
1. `ansible all -m ping` - Test connectivity
2. `ansible servers -m apt -a "name=pkg state=present" -b` - Install
3. `ansible all -m service -a "name=svc state=started" -b` - Start service
4. `ansible all -m copy -a "src=/local dest=/remote"` - Copy files
5. `ansible all -m shell -a "ps aux | grep nginx"` - Run command with pipes

**Add These 5:**
6. `ansible servers -m user -a "name=user state=present" -b` - Create user
7. `ansible all -m setup -a "filter=ansible_os_family"` - Get facts
8. `ansible servers -m lineinfile -a "path=/file line='text'"` - Edit file
9. `ansible servers -m fetch -a "src=/remote dest=/local"` - Download file
10. `ansible all -m file -a "path=/dir state=directory"` - Create directory

**Know These Options:**
- `-b` = sudo
- `-K` = ask password
- `-e` = variables
- `-v` = verbose
- `--check` = dry run
- `-f 20` = parallel

**That's it! Interview ready! 🚀**

---

**Print this card and keep at desk!**
