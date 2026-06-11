# Ansible-Doc Command: Complete Usage Guide & Interview Questions

## Table of Contents
1. [Introduction](#introduction)
2. [Installation & Setup](#installation--setup)
3. [Basic Syntax](#basic-syntax)
4. [Command Options](#command-options)
5. [Usage Examples](#usage-examples)
6. [Practical Scenarios](#practical-scenarios)
7. [Interview Questions](#interview-questions)

---

## Introduction

`ansible-doc` is a command-line tool that provides documentation for Ansible modules, plugins, and roles. It's essential for understanding module parameters, return values, and usage examples without leaving the terminal.

### Key Features
- View module documentation
- Search for specific modules
- List all available modules
- Display plugin documentation
- Show examples and return values
- Extract documentation in various formats

---

## Installation & Setup

### Prerequisites
```bash
# Install Ansible
sudo apt-get install ansible

# Verify installation
ansible-doc --version

# Output example:
# ansible-doc [core 2.14.0]

# Verify ansible-doc is available
which ansible-doc
```

### Check Ansible Version
```bash
ansible --version
```

---

## Basic Syntax

### General Format
```bash
ansible-doc [options] [module_name]
```

### Simple Module Documentation
```bash
# View documentation for a specific module
ansible-doc copy

# View documentation for a module with parameters
ansible-doc -l

# View documentation in JSON format
ansible-doc -j copy
```

---

## Command Options

### Comprehensive Options List

| Option | Short | Purpose | Example |
|--------|-------|---------|---------|
| `--list` | `-l` | List all available modules | `ansible-doc -l` |
| `--json` | `-j` | Output in JSON format | `ansible-doc -j copy` |
| `--snippet` | `-s` | Show playbook snippet | `ansible-doc -s copy` |
| `--type` | `-t` | Specify plugin type | `ansible-doc -t module copy` |
| `--search` | `-F` | Search for modules | `ansible-doc -F file` |
| `--verbose` | `-v` | Increase verbosity | `ansible-doc -v copy` |
| `--playbook-dir` | | Specify playbook directory | `ansible-doc --playbook-dir /path` |
| `--version` | | Show version information | `ansible-doc --version` |
| `--help` | `-h` | Display help message | `ansible-doc -h` |

### Detailed Option Explanations

#### 1. List All Modules (`-l` / `--list`)
```bash
# List all installed modules
ansible-doc -l

# Output shows module names and descriptions:
# community.aws.acm                    Request or delete AWS Certificate Manager certificates
# community.aws.acm_info               List AWS Certificate Manager certificate metadata
# ansible.builtin.add_host             Add a host to the ansible-inventory
# ...

# List modules with grep filtering
ansible-doc -l | grep -i file
ansible-doc -l | grep -i network
```

#### 2. JSON Output (`-j` / `--json`)
```bash
# Get documentation in JSON format
ansible-doc -j copy

# Pipe to jq for filtering
ansible-doc -j copy | jq '.copy.options | keys'

# Save to file
ansible-doc -j copy > copy_module.json
```

#### 3. Playbook Snippet (`-s` / `--snippet`)
```bash
# Show YAML snippet for quick usage
ansible-doc -s copy

# Output example:
# - name: Copy files to remote locations
#   ansible.builtin.copy:
#     backup: null
#     checksum: null
#     content: null
#     decrypt: null
#     dest: null
#     directory_mode: null
#     force: true
#     follow: false
#     group: null
#     local_follow: true
#     mode: null
#     owner: null
#     remote_src: false
#     selevel: null
#     serole: null
#     setype: null
#     seuser: null
#     unsafe_writes: false
```

#### 4. Plugin Type (`-t` / `--type`)
```bash
# Specify type of plugin to document
ansible-doc -t module copy       # Module (default)
ansible-doc -t inventory script  # Inventory plugin
ansible-doc -t callback debug    # Callback plugin
ansible-doc -t filter upper      # Filter plugin
ansible-doc -t test file         # Test plugin
ansible-doc -t lookup file       # Lookup plugin

# List all types available
ansible-doc -l -t callback
ansible-doc -l -t filter
ansible-doc -l -t lookup
```

#### 5. Search Modules (`-F` / `--search`)
```bash
# Search for modules by keyword
ansible-doc -F package

# Output: Lists all modules containing "package"
# community.general.pacman
# ansible.builtin.apt
# ansible.builtin.yum
# ansible.builtin.pip

# Case-insensitive search
ansible-doc -F -i file
```

#### 6. Verbose Output (`-v` / `--verbose`)
```bash
# Increase verbosity levels
ansible-doc -v copy        # Level 1
ansible-doc -vv copy       # Level 2
ansible-doc -vvv copy      # Level 3
```

---

## Usage Examples

### Example 1: Basic Module Documentation
```bash
# View complete documentation for 'copy' module
ansible-doc copy

# Sample Output:
# > COPY    (/usr/lib/python3/dist-packages/ansible/modules/files/copy.py)
#
#   The `copy' module copies files to remote locations. Use the
#   `ansible.builtin.fetch' module to get files from remote systems. If
#   you need variable interpolation in copied files, use the
#   `template' module instead.
#
# OPTIONS (= is mandatory):
#
# - backup
#     Create a backup file including the timestamp information so you
#     can recover the original file if you mistakenly overwrite it with
#     a new one.
#     [Default: False]
#     type: bool
```

### Example 2: View Snippet for Quick Reference
```bash
ansible-doc -s file

# Output: YAML format with all parameters ready to use
```

### Example 3: Search and Display
```bash
# Search for all user-related modules
ansible-doc -F user
ansible-doc user

# Search for network modules
ansible-doc -F network | head -20
```

### Example 4: JSON Output for Parsing
```bash
# Get structured data
ansible-doc -j service | jq '.service.description'

# Extract options
ansible-doc -j copy | jq '.copy.options.dest'

# Get return values
ansible-doc -j copy | jq '.copy.return'
```

### Example 5: List Specific Plugin Types
```bash
# List all filters
ansible-doc -l -t filter

# List all tests
ansible-doc -l -t test

# List all lookup plugins
ansible-doc -l -t lookup

# List all callback plugins
ansible-doc -l -t callback
```

### Example 6: Working with Collections
```bash
# Document module from specific collection
ansible-doc community.general.apt_repository

# List modules from specific collection
ansible-doc -l | grep community.general

# Search in collection
ansible-doc -F "community.aws"
```

---

## Practical Scenarios

### Scenario 1: Quick Module Lookup During Playbook Development
```bash
# Developer needs to know copy module parameters
ansible-doc -s copy | less

# Quickly check if 'backup' parameter exists
ansible-doc copy | grep -A 3 "backup"
```

### Scenario 2: Understanding Return Values
```bash
# Check what the 'shell' module returns
ansible-doc shell | grep -A 20 "RETURN VALUES"

# JSON format for programmatic access
ansible-doc -j shell | jq '.shell.return.cmd'
```

### Scenario 3: Finding Alternatives to Deprecated Modules
```bash
# Search for replaced modules
ansible-doc -F deprecated

# Check module version info
ansible-doc copy | grep -i version
```

### Scenario 4: Learning About Module Options
```bash
# View all modules that accept 'async' parameter
ansible-doc -F async

# Check shell module for remote execution options
ansible-doc shell | grep -i "async\|timeout"
```

### Scenario 5: Integration with grep and awk
```bash
# Find all modules with certain capabilities
ansible-doc -l | grep cloud | head -10

# Count available modules
ansible-doc -l | wc -l

# Search for idempotent-related info
ansible-doc copy | grep -i idempotent
```

### Scenario 6: Creating Documentation
```bash
# Export all module docs to JSON
ansible-doc -l -j > all_modules.json

# Create custom documentation
for module in copy file template; do
  echo "=== $module ===" >> modules_doc.txt
  ansible-doc $module >> modules_doc.txt
  echo "" >> modules_doc.txt
done
```

---

## Advanced Usage

### Filter Documentation by Attributes
```bash
# Find modules that support async
for module in $(ansible-doc -l | awk '{print $1}'); do
  if ansible-doc "$module" 2>/dev/null | grep -q "async_"; then
    echo "$module supports async"
  fi
done
```

### Create Module Cheat Sheet
```bash
#!/bin/bash
# Script to create module cheat sheet

cat > module_cheatsheet.md << EOF
# Common Ansible Modules Cheat Sheet

EOF

for mod in copy file template shell command user group service; do
  echo "## $mod" >> module_cheatsheet.md
  ansible-doc -s "$mod" >> module_cheatsheet.md
  echo "" >> module_cheatsheet.md
done
```

### Compare Modules
```bash
# Compare copy and template modules
echo "=== COPY ===" && ansible-doc copy | head -50
echo -e "\n=== TEMPLATE ===" && ansible-doc template | head -50
```

### Module Compatibility Check
```bash
# Check which version introduced a module
ansible-doc copy | grep -i "added in\|version"

# Find all modules added in recent versions
ansible-doc -l | while read -r module desc; do
  ansible-doc "$module" 2>/dev/null | grep "added in 2.14" && echo "$module"
done
```

---

## Complete Example Workflow

### Scenario: Setting up a web server playbook

```bash
# Step 1: Search for package management modules
ansible-doc -F package

# Step 2: View apt module documentation
ansible-doc apt

# Step 3: Get snippet for quick reference
ansible-doc -s apt

# Step 4: Check file permission module
ansible-doc file
ansible-doc -s file

# Step 5: Review service module
ansible-doc service
ansible-doc -s service

# Step 6: Create playbook using gathered knowledge
cat > web_setup.yml << 'PLAY'
---
- hosts: webservers
  tasks:
    - name: Install packages
      ansible.builtin.apt:
        name: "{{ packages }}"
        state: present
      vars:
        packages:
          - nginx
          - curl

    - name: Configure web root
      ansible.builtin.file:
        path: /var/www/html
        state: directory
        mode: '0755'
        owner: www-data
        group: www-data

    - name: Start nginx service
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes
PLAY
```

---

## Troubleshooting

### Module Not Found
```bash
# Check if module is installed
ansible-doc module_name

# Error: [Errno 2] No such file or directory
# Solution: Install the collection containing the module
ansible-galaxy collection install community.general

# Then try again
ansible-doc community.general.module_name
```

### Unable to Load Documentation
```bash
# Check Ansible configuration
cat ~/.ansible.cfg

# Validate Ansible installation
ansible-inventory -i localhost --list

# Check PYTHONPATH
echo $PYTHONPATH

# Update Ansible
pip install --upgrade ansible
```

### JSON Parse Errors
```bash
# Validate JSON output
ansible-doc -j copy | python -m json.tool

# Or with jq
ansible-doc -j copy | jq . > /dev/null && echo "Valid JSON"
```

---

## Interview Questions & Answers

### Basic Level

#### Q1: What is `ansible-doc` and what is its primary purpose?
**Answer:**
`ansible-doc` is a command-line utility in Ansible that displays documentation for Ansible modules, plugins, and collections. It allows administrators and developers to:
- View module documentation without leaving the terminal
- Learn about module parameters and options
- See example usage
- Understand return values
- Search for specific modules

Example:
```bash
ansible-doc copy
```

---

#### Q2: What is the difference between `-l` and `-s` options?
**Answer:**
- **`-l` (list)**: Lists all available modules with brief descriptions
  ```bash
  ansible-doc -l
  # Output: module_name    brief_description
  ```
  
- **`-s` (snippet)**: Shows a playbook snippet with all parameters in YAML format
  ```bash
  ansible-doc -s copy
  # Output: A ready-to-use YAML task template
  ```

---

#### Q3: How would you search for modules related to a specific task?
**Answer:**
Use the `-F` (search) flag with a keyword:
```bash
# Search for all modules containing 'file'
ansible-doc -F file

# Search for package-related modules
ansible-doc -F package

# Combine with grep for more specific results
ansible-doc -l | grep -i network | head -10
```

---

#### Q4: What does the `-t` option do?
**Answer:**
The `-t` (type) option specifies the type of plugin to document. Different plugin types available:

```bash
ansible-doc -t module copy          # Document a module
ansible-doc -t filter upper         # Document a filter plugin
ansible-doc -t test file            # Document a test plugin
ansible-doc -t lookup file          # Document a lookup plugin
ansible-doc -t callback debug       # Document a callback plugin
ansible-doc -t inventory script     # Document an inventory plugin
```

**Common plugin types:**
- `module` - Ansible modules (default)
- `filter` - Jinja2 filters
- `test` - Jinja2 tests
- `lookup` - Lookup plugins
- `callback` - Output/notification callbacks
- `inventory` - Inventory plugins

---

#### Q5: How would you get structured output from `ansible-doc`?
**Answer:**
Use the `-j` (JSON) option to get machine-readable output:

```bash
# Get JSON output
ansible-doc -j copy

# Parse with jq
ansible-doc -j copy | jq '.copy.options.dest'

# Extract description
ansible-doc -j copy | jq '.copy.description'

# Get all option names
ansible-doc -j copy | jq '.copy.options | keys'

# Export to file
ansible-doc -j copy > copy_module.json
```

---

### Intermediate Level

#### Q6: Explain how you would use `ansible-doc` to compare two modules.
**Answer:**
To compare two modules like `copy` and `template`:

```bash
# Method 1: Side-by-side view
ansible-doc copy | head -100
ansible-doc template | head -100

# Method 2: Extract and compare options using JSON
ansible-doc -j copy | jq '.copy.options | keys' > copy_options.txt
ansible-doc -j template | jq '.template.options | keys' > template_options.txt

# Compare files
diff copy_options.txt template_options.txt

# Method 3: Custom comparison script
bash <<'EOF'
echo "=== Common Options ==="
comm -12 \
  <(ansible-doc -j copy | jq -r '.copy.options | keys[]' | sort) \
  <(ansible-doc -j template | jq -r '.template.options | keys[]' | sort)

echo -e "\n=== Copy Only ==="
comm -23 \
  <(ansible-doc -j copy | jq -r '.copy.options | keys[]' | sort) \
  <(ansible-doc -j template | jq -r '.template.options | keys[]' | sort)
EOF
```

---

#### Q7: How would you create a module documentation inventory for your team?
**Answer:**
```bash
#!/bin/bash
# Create comprehensive module documentation

# Step 1: Export all modules as JSON
ansible-doc -j -l > /tmp/all_modules.json

# Step 2: Create HTML documentation
cat > /tmp/module_docs.html << 'HTML'
<!DOCTYPE html>
<html>
<head><title>Module Documentation</title></head>
<body>
<h1>Ansible Modules</h1>
HTML

# Step 3: Generate module entries
ansible-doc -l | while read -r module description; do
  echo "<h2>$module</h2>" >> /tmp/module_docs.html
  echo "<p>$description</p>" >> /tmp/module_docs.html
  echo "<h3>Usage:</h3>" >> /tmp/module_docs.html
  echo "<pre>" >> /tmp/module_docs.html
  ansible-doc -s "$module" 2>/dev/null >> /tmp/module_docs.html
  echo "</pre>" >> /tmp/module_docs.html
done

echo "</body></html>" >> /tmp/module_docs.html

# Step 4: Distribute documentation
cp /tmp/module_docs.html /shared/team/ansible_modules.html
```

---

#### Q8: You need to find all modules that have been added in a specific Ansible version. How would you do it?
**Answer:**
```bash
#!/bin/bash
# Find modules added in specific version

VERSION="2.14"
TARGET_VERSION="added in $VERSION"

echo "Modules added in Ansible $VERSION:"
echo "================================="

ansible-doc -l | awk '{print $1}' | while read -r module; do
  if ansible-doc "$module" 2>/dev/null | grep -q "$TARGET_VERSION"; then
    echo "$module"
  fi
done

# Alternative using JSON
ansible-doc -j -l 2>/dev/null | python3 -c "
import sys, json
data = json.load(sys.stdin)
for module, info in data.items():
    if 'version_added' in info and '2.14' in info['version_added']:
        print(f'{module}: {info[\"version_added\"]}')"
```

---

#### Q9: How would you identify breaking changes between Ansible versions using `ansible-doc`?
**Answer:**
```bash
#!/bin/bash
# Script to identify changes

# Check deprecated parameters
check_deprecated_params() {
  local module=$1
  echo "Checking $module for deprecated parameters..."
  
  ansible-doc -j "$module" 2>/dev/null | jq -r '.["'$module'"].options | to_entries[] | 
    select(.value.deprecated != null) | 
    .key + " - " + .value.deprecated.why' 2>/dev/null
}

# Check deprecated modules
echo "=== Potentially Deprecated Modules ==="
ansible-doc -l | grep -i deprecated

# Check specific module
for mod in copy file template; do
  check_deprecated_params "$mod"
done

# Identify version-specific features
echo -e "\n=== Version-Specific Features ==="
ansible-doc -j copy 2>/dev/null | jq '.copy.options | to_entries[] | 
  select(.value.version_added != null) | 
  {name: .key, added_in: .value.version_added}'
```

---

#### Q10: What's the relationship between `ansible-doc` and Ansible collections?
**Answer:**
```bash
# 1. Collections provide extended modules
# ansible-doc can document collection modules

# 2. List modules from specific collection
ansible-doc -l | grep "^community\."
ansible-doc -l | grep "^ansible.windows"
ansible-doc -l | grep "^kubernetes\."

# 3. Document collection-specific modules
ansible-doc community.general.apt_repository
ansible-doc community.aws.s3

# 4. Find which collection provides a module
ansible-doc -l | grep "systemctl"
# Output: community.general.systemctl

# 5. View collection structure
ansible-doc -l -t module | grep "^azure\."

# 6. List available collections
ansible-galaxy collection list

# 7. Install and document a collection
ansible-galaxy collection install community.aws
ansible-doc -l | grep "^community.aws"
ansible-doc community.aws.s3
```

---

### Advanced Level

#### Q11: How would you automate the creation of a module compatibility matrix across different Ansible versions?
**Answer:**
```bash
#!/bin/bash
# Module compatibility matrix generator

create_compatibility_matrix() {
  local modules=("copy" "file" "template" "shell" "command" "apt" "yum")
  
  cat > compatibility_matrix.csv << 'CSV'
Module,Parameters,Async Support,Async_Val,Check Mode,Return Values
CSV

  for module in "${modules[@]}"; do
    echo "Processing: $module"
    
    # Get module info in JSON
    local json=$(ansible-doc -j "$module" 2>/dev/null)
    
    # Extract parameters count
    local param_count=$(echo "$json" | jq ".\"$module\".options | length")
    
    # Check async support
    local async_support=$(echo "$json" | jq ".\"$module\".options | has(\"async_val\")" 2>/dev/null)
    
    # Check mode support
    local check_mode=$(echo "$json" | jq ".\"$module\".supports_check_mode" 2>/dev/null)
    
    # Get return values
    local returns=$(echo "$json" | jq ".\"$module\".return | length" 2>/dev/null)
    
    echo "$module,$param_count,$async_support,true,$check_mode,$returns" >> compatibility_matrix.csv
  done
  
  cat compatibility_matrix.csv
}

create_compatibility_matrix
```

---

#### Q12: Design a system to keep module documentation synchronized with playbook development.
**Answer:**
```bash
#!/bin/bash
# Module documentation sync system

# 1. Create module reference database
create_module_db() {
  local db_dir="/var/lib/ansible/module_db"
  mkdir -p "$db_dir"
  
  # Export all modules
  ansible-doc -j -l > "$db_dir/modules_index.json"
  
  # Create individual module docs
  ansible-doc -l | awk '{print $1}' | while read -r module; do
    ansible-doc -j "$module" > "$db_dir/${module//\//_}.json" 2>/dev/null
  done
  
  echo "Module database created at: $db_dir"
}

# 2. Validate playbook modules
validate_playbook() {
  local playbook=$1
  local db_dir="/var/lib/ansible/module_db"
  
  # Extract modules from playbook
  grep -o "ansible\.\w\+\.\w\+" "$playbook" | sort -u | while read -r module; do
    if [ ! -f "$db_dir/${module//\//_}.json" ]; then
      echo "WARNING: Module $module not documented"
    fi
  done
}

# 3. Generate module usage report
generate_usage_report() {
  local playbook_dir=$1
  
  echo "Module Usage Report"
  echo "==================="
  
  # Find all modules used
  grep -rh "ansible\." "$playbook_dir" | \
    grep -o "ansible\.\w\+\.\w\+" | \
    sort | uniq -c | sort -rn
}

# 4. Check for deprecated modules in playbooks
check_deprecated() {
  local playbook_dir=$1
  
  echo "Checking for deprecated modules..."
  
  find "$playbook_dir" -name "*.yml" -o -name "*.yaml" | while read -r file; do
    grep -o "ansible\.\w\+\.\w\+" "$file" | sort -u | while read -r module; do
      if ansible-doc "$module" 2>/dev/null | grep -q "DEPRECATED"; then
        echo "DEPRECATED: $module in $file"
      fi
    done
  done
}

# Usage
create_module_db
validate_playbook "playbook.yml"
generate_usage_report "/path/to/playbooks"
check_deprecated "/path/to/playbooks"
```

---

#### Q13: How would you troubleshoot issues with `ansible-doc` not displaying documentation correctly?
**Answer:**
```bash
#!/bin/bash
# Comprehensive troubleshooting script

troubleshoot_ansible_doc() {
  echo "=== Ansible-Doc Troubleshooting ==="
  
  # 1. Check installation
  echo -e "\n1. Checking Ansible Installation..."
  which ansible-doc
  ansible-doc --version
  
  # 2. Check Python configuration
  echo -e "\n2. Checking Python Configuration..."
  python3 -c "import ansible; print(f'Ansible Location: {ansible.__file__}')"
  
  # 3. Check PYTHONPATH
  echo -e "\n3. Checking PYTHONPATH..."
  echo $PYTHONPATH
  
  # 4. Check Ansible configuration
  echo -e "\n4. Checking Ansible Configuration..."
  ansible-config dump | grep -i "library\|module"
  
  # 5. Test module access
  echo -e "\n5. Testing Module Access..."
  ansible-doc -l 2>&1 | head -5
  
  # 6. Check specific module
  echo -e "\n6. Testing Specific Module (copy)..."
  ansible-doc copy 2>&1 | head -20
  
  # 7. Check JSON output
  echo -e "\n7. Checking JSON Output..."
  ansible-doc -j copy 2>&1 | python3 -m json.tool > /dev/null && echo "JSON output OK"
  
  # 8. Check for collection issues
  echo -e "\n8. Checking Collections..."
  ansible-galaxy collection list | head -10
  
  # 9. Validate collection modules
  echo -e "\n9. Testing Collection Module..."
  ansible-doc community.general.apt_repository 2>&1 | head -20
  
  # 10. Check file permissions
  echo -e "\n10. Checking File Permissions..."
  ls -la $(python3 -c "import ansible; print(ansible.__path__[0])")/ | head -10
}

troubleshoot_ansible_doc
```

---

#### Q14: Create a script that generates intelligent module suggestions based on task requirements.
**Answer:**
```bash
#!/bin/bash
# Intelligent module suggestion system

suggest_modules() {
  local task=$1
  
  echo "Analyzing task: $task"
  echo "Suggested modules:"
  echo "=================="
  
  case $(echo "$task" | tr '[:upper:]' '[:lower:]') in
    *copy*)
      echo "1. ansible.builtin.copy"
      echo "2. ansible.builtin.template"
      ansible-doc -s copy
      ;;
    *install*|*package*)
      echo "1. ansible.builtin.apt"
      echo "2. ansible.builtin.yum"
      echo "3. ansible.builtin.pip"
      ansible-doc -l | grep -i package
      ;;
    *user*)
      echo "1. ansible.builtin.user"
      ansible-doc -s user
      ;;
    *service*)
      echo "1. ansible.builtin.service"
      echo "2. ansible.builtin.systemd"
      ansible-doc -s service
      ;;
    *file*)
      echo "1. ansible.builtin.file"
      ansible-doc -s file
      ;;
    *execute*|*command*)
      echo "1. ansible.builtin.command"
      echo "2. ansible.builtin.shell"
      echo "3. ansible.builtin.script"
      ansible-doc -l | grep -i command
      ;;
    *)
      echo "Searching for relevant modules..."
      ansible-doc -F "$task" | head -10
      ;;
  esac
}

# Interactive suggestion system
interactive_suggest() {
  while true; do
    echo -e "\nWhat task do you need help with?"
    echo "Examples: copy, install, user, service, file, command, or quit"
    read -p "Enter task: " task
    
    [ "$task" = "quit" ] && break
    
    suggest_modules "$task"
  done
}

# Usage
suggest_modules "copy files"
# interactive_suggest
```

---

#### Q15: How would you create a dynamic module reference system that updates automatically with new Ansible releases?
**Answer:**
```bash
#!/bin/bash
# Dynamic module reference system

# 1. Automated update script
auto_update_module_db() {
  local db_path="/var/lib/ansible/module_db"
  local backup_path="/var/lib/ansible/module_db.backup.$(date +%s)"
  
  # Backup existing database
  [ -d "$db_path" ] && cp -r "$db_path" "$backup_path"
  
  # Update Ansible
  echo "Updating Ansible..."
  pip install --upgrade ansible
  
  # Regenerate database
  mkdir -p "$db_path"
  
  # Create index
  ansible-doc -j -l > "$db_path/index.json"
  
  # Generate module catalog with search index
  create_search_index "$db_path"
  
  # Generate statistics
  generate_stats "$db_path"
  
  echo "Module database updated successfully"
  echo "Backup available at: $backup_path"
}

# 2. Create searchable index
create_search_index() {
  local db_path=$1
  local index_file="$db_path/search_index.json"
  
  python3 << PYTHON
import json
import subprocess

index = {}
modules = subprocess.check_output(['ansible-doc', '-l', '-j']).decode()
data = json.loads(modules)

for module_name, module_info in data.items():
    index[module_name] = {
        'description': module_info.get('description', ''),
        'version_added': module_info.get('version_added', ''),
        'deprecated': module_info.get('deprecated', False),
        'namespace': module_name.split('.')[0] if '.' in module_name else 'builtin'
    }

with open('$index_file', 'w') as f:
    json.dump(index, f, indent=2)
PYTHON
}

# 3. Generate statistics
generate_stats() {
  local db_path=$1
  local stats_file="$db_path/statistics.json"
  
  python3 << PYTHON
import json
from pathlib import Path

index_file = Path('$db_path/search_index.json')
with open(index_file) as f:
    modules = json.load(f)

stats = {
    'total_modules': len(modules),
    'builtin_modules': sum(1 for m in modules if modules[m]['namespace'] == 'builtin'),
    'collection_modules': sum(1 for m in modules if modules[m]['namespace'] != 'builtin'),
    'deprecated_count': sum(1 for m in modules if modules[m]['deprecated']),
    'namespaces': list(set(modules[m]['namespace'] for m in modules))
}

with open('$stats_file', 'w') as f:
    json.dump(stats, f, indent=2)

for key, value in stats.items():
    print(f'{key}: {value}')
PYTHON
}

# 4. Search function
search_modules() {
  local query=$1
  local db_path="/var/lib/ansible/module_db"
  
  python3 << PYTHON
import json
import re

with open('$db_path/search_index.json') as f:
    modules = json.load(f)

pattern = re.compile('$query', re.IGNORECASE)
results = {k: v for k, v in modules.items() if pattern.search(k) or pattern.search(v['description'])}

print(f"Found {len(results)} matching modules:")
for mod, info in sorted(results.items()):
    print(f"  {mod}: {info['description'][:60]}...")
PYTHON
}

# 5. Cron job for automated updates
setup_cron() {
  local script_path="$(realpath "$0")"
  
  cat > /etc/cron.d/ansible-doc-update << EOF
# Update Ansible module database daily
0 2 * * * root $script_path auto-update >> /var/log/ansible-doc-update.log 2>&1
EOF
  
  echo "Cron job installed"
}

# Main
case "${1:-}" in
  auto-update) auto_update_module_db ;;
  search) search_modules "$2" ;;
  stats) generate_stats "/var/lib/ansible/module_db" ;;
  setup-cron) setup_cron ;;
  *) echo "Usage: $0 {auto-update|search|stats|setup-cron}" ;;
esac
```

---

## Key Takeaways

### Essential Commands to Remember:
```bash
ansible-doc copy                 # View module docs
ansible-doc -l                   # List all modules
ansible-doc -s copy              # Show YAML snippet
ansible-doc -j copy              # JSON output
ansible-doc -F package           # Search modules
ansible-doc -t filter upper      # View specific plugin type
ansible-doc copy | grep -i param # Search within docs
```

### Best Practices:
1. Always check module documentation before writing tasks
2. Use snippets as templates for consistency
3. Understand return values for error handling
4. Keep track of version-specific features
5. Validate deprecated parameters
6. Use JSON output for automation
7. Integrate `ansible-doc` into CI/CD pipelines

---

## Additional Resources

- Official Documentation: https://docs.ansible.com/
- Ansible Module Index: https://docs.ansible.com/ansible/latest/modules/modules_by_category.html
- Collection Documentation: https://docs.ansible.com/ansible/latest/collections/
- Ansible GitHub: https://github.com/ansible/ansible

---

## Summary

`ansible-doc` is a powerful tool that every Ansible user should master. It provides quick access to comprehensive module documentation without needing to browse external documentation. By understanding its various options and use cases, you can significantly improve your Ansible development workflow and troubleshoot issues more efficiently.

**Remember:** Good documentation practices start with using `ansible-doc` effectively in your daily workflow!
