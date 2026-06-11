# Ansible-Doc Command: Quick Reference & Cheat Sheet

## Quick Command Reference

### Basic Commands
```bash
# View module documentation
ansible-doc copy
ansible-doc file
ansible-doc template

# List all modules
ansible-doc -l

# Search for modules
ansible-doc -F user
ansible-doc -F file

# Get YAML snippet
ansible-doc -s copy

# Get JSON output
ansible-doc -j copy
```

---

## Most Common Use Cases & Commands

### 1. Finding a Module
```bash
# Search by keyword
ansible-doc -F package

# List and filter
ansible-doc -l | grep -i network
ansible-doc -l | grep user
ansible-doc -l | grep service

# Count total modules
ansible-doc -l | wc -l
```

### 2. Understanding Module Parameters
```bash
# View full documentation
ansible-doc copy

# Get only YAML snippet with parameters
ansible-doc -s copy

# Extract specific parameter info
ansible-doc copy | grep -A 5 "backup"
```

### 3. Checking Return Values
```bash
# View what module returns
ansible-doc shell

# Get return values in JSON
ansible-doc -j shell | jq '.shell.return'
```

### 4. Working with Collections
```bash
# Document collection module
ansible-doc community.general.apt_repository

# Find what collection provides a module
ansible-doc -l | grep "my_module"

# List modules from a collection
ansible-doc -l | grep "^community.general"
```

### 5. Viewing Different Plugin Types
```bash
# Document a filter plugin
ansible-doc -t filter upper

# Document a test plugin
ansible-doc -t test file

# Document a lookup plugin
ansible-doc -t lookup file

# List all available filters
ansible-doc -l -t filter
```

---

## Real-World Examples

### Example 1: Setting Up a File Management Task
```bash
# Step 1: Research available modules
ansible-doc -F file

# Step 2: Compare copy vs template
ansible-doc -s copy
ansible-doc -s template

# Step 3: Check file permissions module
ansible-doc -s file

# Step 4: Create playbook
cat > file_management.yml << 'EOF'
---
- hosts: all
  tasks:
    - name: Copy configuration file
      ansible.builtin.copy:
        src: local/config.conf
        dest: /etc/myapp/config.conf
        owner: root
        group: root
        mode: '0644'
        backup: yes

    - name: Set directory permissions
      ansible.builtin.file:
        path: /var/myapp/data
        state: directory
        owner: myapp
        group: myapp
        mode: '0755'
        recurse: yes
EOF
```

### Example 2: Package Management Setup
```bash
# Find package managers
ansible-doc -F package

# Check apt module
ansible-doc apt

# Get apt snippet
ansible-doc -s apt

# Check yum module for RHEL systems
ansible-doc yum

# Create playbook
cat > package_setup.yml << 'EOF'
---
- hosts: debian_systems
  tasks:
    - name: Update apt cache
      ansible.builtin.apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install packages
      ansible.builtin.apt:
        name:
          - git
          - curl
          - wget
        state: present
EOF
```

### Example 3: User and Group Management
```bash
# Check user module
ansible-doc user

# Get user module snippet
ansible-doc -s user

# Check group module
ansible-doc group

# Create playbook
cat > user_management.yml << 'EOF'
---
- hosts: servers
  tasks:
    - name: Create application user
      ansible.builtin.user:
        name: appuser
        password: "{{ password_hash }}"
        groups: sudo,wheel
        shell: /bin/bash
        home: /home/appuser
        createhome: yes
        state: present

    - name: Create application group
      ansible.builtin.group:
        name: appgroup
        gid: 1005
        state: present
EOF
```

### Example 4: Service Management
```bash
# Check service module
ansible-doc service

# Compare service vs systemd
ansible-doc -s service
ansible-doc -s systemd

# Check command to check if service is enabled
ansible-doc service | grep -i enabled

# Create playbook
cat > service_management.yml << 'EOF'
---
- hosts: webservers
  tasks:
    - name: Start and enable nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes
        daemon_reload: yes

    - name: Restart docker service
      ansible.builtin.systemd:
        name: docker
        state: restarted
        daemon_reload: yes
EOF
```

### Example 5: Command Execution
```bash
# Compare command vs shell vs raw
ansible-doc -j command | jq '.command.description'
ansible-doc -j shell | jq '.shell.description'
ansible-doc -j raw | jq '.raw.description'

# Get snippets
ansible-doc -s command
ansible-doc -s shell

# Create playbook
cat > command_execution.yml << 'EOF'
---
- hosts: all
  tasks:
    - name: Run simple command
      ansible.builtin.command: /usr/bin/whoami
      register: whoami_output

    - name: Run shell command with pipes
      ansible.builtin.shell: |
        ps aux | grep nginx
      register: nginx_processes
      changed_when: false
EOF
```

---

## JSON Output Examples

### Extract Module Description
```bash
ansible-doc -j copy | jq '.copy.description'

# Output:
# "The `copy' module copies files to remote locations..."
```

### Get All Parameter Names
```bash
ansible-doc -j copy | jq '.copy.options | keys'

# Output:
# [
#   "backup",
#   "checksum",
#   "content",
#   "decrypt",
#   "dest",
#   ...
# ]
```

### Find Required Parameters
```bash
ansible-doc -j copy | jq '.copy.options | to_entries[] | 
  select(.value.required == true) | .key'

# Output:
# "dest"
```

### Get Default Values
```bash
ansible-doc -j copy | jq '.copy.options | 
  to_entries[] | 
  select(.value.default != null) | 
  {parameter: .key, default: .value.default}'
```

### List All Available Return Keys
```bash
ansible-doc -j service | jq '.service.return | keys'

# Output:
# [
#   "name",
#   "state",
#   "status",
#   "changed"
# ]
```

---

## Practical One-Liners

### Count available modules by collection
```bash
ansible-doc -l | awk -F'.' '{print $1"."$2}' | sort | uniq -c | sort -rn
```

### Find all modules that support async
```bash
ansible-doc -l | awk '{print $1}' | while read m; do 
  ansible-doc -j "$m" 2>/dev/null | jq -e '.["'$m'"].options.async' >/dev/null && echo "$m"
done
```

### Find modules added in specific version
```bash
ansible-doc -j -l 2>/dev/null | python3 -c "import sys, json; 
[print(k) for k,v in json.load(sys.stdin).items() if '2.14' in str(v.get('version_added',''))]"
```

### Create a module documentation snapshot
```bash
ansible-doc -l | awk '{print $1}' | xargs -I {} bash -c 'echo "=== {} ===" && ansible-doc {} | head -50' > module_snapshot.txt
```

### Find duplicate modules across collections
```bash
ansible-doc -l | awk '{print $NF}' | sort | uniq -d
```

### Create formatted documentation for team wiki
```bash
ansible-doc -l | awk '{print $1}' | while read m; do 
  echo "## $m" > "/docs/$m.md"
  ansible-doc "$m" >> "/docs/$m.md"
done
```

---

## Troubleshooting Common Issues

### Issue 1: Module Not Found
```bash
# Error: Module not found

# Solution 1: Check if module exists
ansible-doc -l | grep module_name

# Solution 2: Install collection
ansible-galaxy collection install community.general
ansible-doc community.general.module_name

# Solution 3: Check Ansible path
python3 -c "import ansible; print(ansible.__path__[0])"
```

### Issue 2: JSON Parse Error
```bash
# Error: JSON parsing fails

# Solution: Verify JSON validity
ansible-doc -j copy | python3 -m json.tool > /dev/null && echo "Valid JSON"

# Debug: Check raw output
ansible-doc -j copy | head -20
```

### Issue 3: Documentation Not Displaying
```bash
# Verify Ansible installation
ansible --version
which ansible-doc

# Check Python can import ansible
python3 -c "import ansible; print('OK')"

# Reinstall if needed
pip install --upgrade ansible
```

### Issue 4: Collection Module Not Found
```bash
# Check installed collections
ansible-galaxy collection list

# Install missing collection
ansible-galaxy collection install community.aws

# Try again
ansible-doc community.aws.s3
```

---

## Combining ansible-doc with Other Tools

### Using with grep
```bash
# Find modules supporting check mode
ansible-doc copy | grep -i check

# Find all async-related parameters
ansible-doc shell | grep -i async

# Look for deprecation warnings
ansible-doc apt | grep -i deprecat
```

### Using with jq
```bash
# Pretty print module options
ansible-doc -j copy | jq '.copy.options'

# Extract notes
ansible-doc -j copy | jq '.copy.notes[]'

# Get examples
ansible-doc -j copy | jq '.copy.examples'
```

### Using with sed/awk
```bash
# Extract module names and descriptions
ansible-doc -l | awk '{print $1 " -> " $NF}'

# Create CSV output
ansible-doc -l | awk -F'\t' '{print $1","NF-1}'
```

### Using with less for pagination
```bash
# Page through long documentation
ansible-doc copy | less

# Jump to sections
ansible-doc copy | grep -A 20 "OPTIONS"
```

---

## Performance Tips

### Cache Module Documentation
```bash
# Export all modules once
ansible-doc -j -l > ~/.ansible/module_cache.json

# Reference cached data
jq '.["copy"]' ~/.ansible/module_cache.json
```

### Optimize Search
```bash
# Instead of searching every time
ansible-doc -l | grep keyword

# Use grep in pipe
ansible-doc -l | grep -E "(keyword1|keyword2|keyword3)"
```

### Parallel Documentation Generation
```bash
# Generate docs for multiple modules in parallel
ansible-doc -l | awk '{print $1}' | \
  xargs -P 4 -I {} bash -c 'ansible-doc {} > {}.txt'
```

---

## Integration Examples

### Git Pre-Commit Hook
```bash
#!/bin/bash
# .git/hooks/pre-commit

# Verify all modules used in playbooks are documented
for file in $(git diff --cached --name-only | grep -E '\.(yml|yaml)$'); do
  grep -o "ansible\.\w\+\.\w\+" "$file" | sort -u | while read module; do
    ansible-doc "$module" > /dev/null 2>&1 || \
      echo "WARNING: Undocumented module $module in $file"
  done
done
```

### CI/CD Pipeline Integration
```bash
#!/bin/bash
# scripts/validate_playbooks.sh

validate_modules() {
  local playbook_dir=$1
  local errors=0
  
  find "$playbook_dir" -name "*.yml" -o -name "*.yaml" | while read file; do
    grep -o "ansible\.\w\+\.\w\+" "$file" | sort -u | while read module; do
      if ! ansible-doc "$module" > /dev/null 2>&1; then
        echo "ERROR: Module $module not found or documented"
        ((errors++))
      fi
    done
  done
  
  return $errors
}

validate_modules "./playbooks"
```

### Documentation Server
```bash
#!/bin/bash
# Generate HTML documentation server

generate_html_docs() {
  local output_dir="/var/www/ansible-docs"
  mkdir -p "$output_dir"
  
  cat > "$output_dir/index.html" << 'HTML'
<!DOCTYPE html>
<html>
<head>
  <title>Ansible Modules</title>
  <style>
    body { font-family: Arial; margin: 20px; }
    .module { border: 1px solid #ddd; padding: 10px; margin: 10px 0; }
    .module h2 { margin: 0 0 10px 0; }
  </style>
</head>
<body>
<h1>Ansible Module Documentation</h1>
<div id="modules"></div>
<script src="modules.js"></script>
</body>
</html>
HTML
  
  # Generate modules.js with module data
  echo "var modules = [];" > "$output_dir/modules.js"
  
  ansible-doc -j -l 2>/dev/null | python3 -c "
import sys, json
data = json.load(sys.stdin)
print('var modules = ' + json.dumps(data) + ';')
" >> "$output_dir/modules.js"
  
  echo "Documentation generated at: $output_dir"
}

generate_html_docs
```

---

## Best Practices Checklist

- [ ] Always check module documentation before writing tasks
- [ ] Use `-s` (snippet) to get YAML templates
- [ ] Review return values for error handling
- [ ] Check version requirements and deprecations
- [ ] Validate parameters against documentation
- [ ] Use JSON output for automation and scripting
- [ ] Keep module documentation in version control
- [ ] Integrate ansible-doc into CI/CD pipelines
- [ ] Cache documentation for performance
- [ ] Create team documentation from ansible-doc output

---

## Resources

- Check Ansible documentation online: https://docs.ansible.com/
- Module index: https://docs.ansible.com/ansible/latest/modules/modules_by_category.html
- Collections: https://docs.ansible.com/ansible/latest/collections/
- Jinja2 filters: https://docs.ansible.com/ansible/latest/user_guide/playbooks_filters.html
- Lookup plugins: https://docs.ansible.com/ansible/latest/plugins/lookup.html

---

## Summary

This cheat sheet provides quick access to common `ansible-doc` commands and patterns. Master these techniques to significantly improve your Ansible workflow efficiency!

**Pro Tip:** Add `ansible-doc` command usage to your shell aliases for faster access:
```bash
# Add to ~/.bashrc or ~/.zshrc
alias adoc='ansible-doc'
alias adocs='ansible-doc -s'
alias adocl='ansible-doc -l'
alias adocf='ansible-doc -F'
```
