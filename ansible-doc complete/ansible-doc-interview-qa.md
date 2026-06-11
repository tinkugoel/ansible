# Ansible-Doc: Detailed Interview Questions & Answers

## Table of Contents
1. [Basic Level Questions](#basic-level-questions)
2. [Intermediate Level Questions](#intermediate-level-questions)
3. [Advanced Level Questions](#advanced-level-questions)
4. [Scenario-Based Questions](#scenario-based-questions)
5. [Problem-Solving Questions](#problem-solving-questions)

---

## Basic Level Questions

### Q1: Explain what `ansible-doc` is and when you would use it.

**Answer:**

`ansible-doc` is a command-line tool provided by Ansible that displays documentation for Ansible modules, plugins, and collections directly from your terminal. 

**When to use it:**
- During playbook development to understand module parameters
- When you're unfamiliar with a module's usage
- To check return values and error handling
- To verify supported parameters for a module
- To understand version-specific features
- When working offline (no internet access)

**Example:**
```bash
# Quick documentation lookup
ansible-doc copy

# Get YAML snippet for immediate use
ansible-doc -s file
```

**Why it's valuable:**
- Faster than switching to web browser
- Integrated with your Ansible installation
- Always matches your installed version
- Helps in terminal-based workflows
- Essential for documentation-driven development

---

### Q2: What are the basic options you can use with `ansible-doc`?

**Answer:**

The main options are:

| Option | Description | Example |
|--------|-------------|---------|
| `-l, --list` | List all available modules | `ansible-doc -l` |
| `-s, --snippet` | Show playbook snippet | `ansible-doc -s copy` |
| `-j, --json` | Output in JSON format | `ansible-doc -j copy` |
| `-F, --search` | Search for modules | `ansible-doc -F user` |
| `-t, --type` | Specify plugin type | `ansible-doc -t filter upper` |
| `-h, --help` | Show help message | `ansible-doc -h` |
| `-v, --verbose` | Increase verbosity | `ansible-doc -v copy` |

**Quick reference:**
```bash
# Most commonly used
ansible-doc copy          # View docs
ansible-doc -l           # List all
ansible-doc -s copy      # YAML snippet
ansible-doc -F user      # Search
ansible-doc -j copy      # JSON format
```

---

### Q3: How do you search for a specific module if you don't know its exact name?

**Answer:**

Use the `-F` (search) flag:

```bash
# Search for module containing 'user'
ansible-doc -F user
# Output:
# ansible.builtin.user
# community.general.xfails_user
# community.general.sudoers_user

# Search for package-related modules
ansible-doc -F package

# Combine with grep for filtering
ansible-doc -l | grep -i network

# Search with pattern
ansible-doc -l | grep "^ansible.builtin.*file"
```

**Alternative methods:**
```bash
# Search with less for browsing
ansible-doc -l | less

# Count matching modules
ansible-doc -l | grep -c "user"

# Get just the names
ansible-doc -F user | awk '{print $1}'

# Search for multiple keywords
ansible-doc -l | grep -E "(copy|file|template)"
```

---

### Q4: What's the difference between viewing full documentation and getting a snippet?

**Answer:**

| Aspect | Full Documentation | Snippet |
|--------|-------------------|---------|
| Command | `ansible-doc copy` | `ansible-doc -s copy` |
| Content | Complete details, examples, return values | YAML template with parameters |
| Size | Longer, more comprehensive | Concise, ready to use |
| Use Case | Learning, understanding details | Quick task creation |
| Format | Text narrative | YAML format |

**Example comparison:**

Full documentation:
```bash
$ ansible-doc copy

> COPY    (/usr/lib/python3/dist-packages/ansible/modules/files/copy.py)

        The `copy' module copies files to remote locations. Use the
        `ansible.builtin.fetch' module to get files from remote systems...

OPTIONS (= is mandatory):

- backup
        Create a backup file including the timestamp information
        [Default: False]
        type: bool
```

Snippet:
```bash
$ ansible-doc -s copy

- name: Copy files to remote locations
  ansible.builtin.copy:
    backup: null
    content: null
    dest: null
    ...
```

**When to use each:**
- **Full docs**: Learning, researching, understanding return values
- **Snippet**: Creating task quickly, copy-paste into playbook

---

### Q5: How do you view documentation for plugins (filters, tests, lookups) instead of modules?

**Answer:**

Use the `-t` (type) option to specify plugin type:

```bash
# View filter plugin documentation
ansible-doc -t filter upper

# View test plugin documentation
ansible-doc -t test file

# View lookup plugin documentation
ansible-doc -t lookup file

# View callback plugin documentation
ansible-doc -t callback debug

# View inventory plugin documentation
ansible-doc -t inventory script

# List all available filters
ansible-doc -l -t filter

# List all available tests
ansible-doc -l -t test
```

**Common plugin types:**
- `module` - Ansible modules (default)
- `filter` - Jinja2 filters for templating
- `test` - Jinja2 tests for conditionals
- `lookup` - Lookup plugins for retrieving data
- `callback` - Output/notification callbacks
- `inventory` - Inventory source plugins
- `connection` - Connection protocols
- `vars` - Variable plugins

**Example workflow:**
```bash
# Developer needs to format a string with filter
ansible-doc -t filter upper

# Use in playbook
- debug: msg="{{ my_variable | upper }}"
```

---

### Q6: Explain how to extract structured data from `ansible-doc` output.

**Answer:**

Use the `-j` (JSON) option with JSON parsing tools:

```bash
# Basic JSON output
ansible-doc -j copy | python3 -m json.tool

# Parse with jq (recommended)
ansible-doc -j copy | jq '.'

# Extract specific section
ansible-doc -j copy | jq '.copy.description'

# Get all parameter names
ansible-doc -j copy | jq '.copy.options | keys'

# Extract default values
ansible-doc -j copy | jq '.copy.options[] | select(.default != null)'

# Get version information
ansible-doc -j copy | jq '.copy.version_added'
```

**Common jq patterns:**
```bash
# Extract parameter with its type
ansible-doc -j copy | jq '.copy.options.dest'

# Get description of specific parameter
ansible-doc -j copy | jq '.copy.options.owner.description'

# List parameters with defaults
ansible-doc -j copy | jq '.copy.options | 
  to_entries[] | 
  select(.value.default != null) | 
  {name: .key, default: .value.default}'

# Export to file
ansible-doc -j copy > copy_module.json
```

---

### Q7: How do you find modules that were added or changed in a specific Ansible version?

**Answer:**

```bash
# Check module for version information
ansible-doc copy | grep -i "version_added\|added in"

# Using JSON to find version info
ansible-doc -j copy | jq '.copy.version_added'

# Find all modules added in specific version
ansible-doc -j -l 2>/dev/null | python3 << 'PYTHON'
import json, sys
modules = json.load(sys.stdin)
version = "2.14"
for mod_name, mod_info in modules.items():
    if version in str(mod_info.get('version_added', '')):
        print(f"{mod_name}: {mod_info.get('version_added')}")
PYTHON

# Bash approach to find specific version
ansible-doc -l | awk '{print $1}' | while read module; do
  version=$(ansible-doc -j "$module" 2>/dev/null | jq -r '.["'$module'"].version_added // "unknown"')
  echo "$module: $version"
done | grep "2.14"
```

**Practical use case:**
```bash
# Check compatibility with Ansible 2.13
target_version="2.13"
echo "Modules available in Ansible $target_version:"
ansible-doc -l | awk '{print $1}' | while read m; do
  added=$(ansible-doc -j "$m" 2>/dev/null | jq -r '.["'$m'"].version_added // "builtin"')
  # Compare versions
  if [[ "$added" == "builtin" ]] || [[ "$added" < "2.14" ]]; then
    echo "$m (added: $added)"
  fi
done
```

---

## Intermediate Level Questions

### Q8: How would you create a quick reference card for your team showing the most commonly used modules?

**Answer:**

```bash
#!/bin/bash
# Script to create module reference card

create_reference_card() {
  local output_file="team_module_reference.md"
  
  cat > "$output_file" << 'EOF'
# Team Ansible Module Reference

## File Operations
EOF

  # Common modules to document
  declare -a modules=("copy" "file" "template" "fetch")
  
  for mod in "${modules[@]}"; do
    echo -e "\n### $mod\n" >> "$output_file"
    echo '```yaml' >> "$output_file"
    ansible-doc -s "$mod" >> "$output_file"
    echo '```' >> "$output_file"
  done
  
  # Add package management section
  cat >> "$output_file" << 'EOF'

## Package Management
EOF

  declare -a pkg_modules=("apt" "yum" "pip")
  for mod in "${pkg_modules[@]}"; do
    echo -e "\n### $mod\n" >> "$output_file"
    echo '```yaml' >> "$output_file"
    ansible-doc -s "$mod" >> "$output_file"
    echo '```' >> "$output_file"
  done
  
  echo "Reference card created: $output_file"
}

create_reference_card

# Also create JSON reference for tools
create_json_reference() {
  python3 << 'PYTHON'
import json
import subprocess
import sys

modules_to_doc = [
    "copy", "file", "template", 
    "apt", "yum", "pip",
    "service", "user", "group"
]

reference = {}

for module in modules_to_doc:
    try:
        result = subprocess.run(
            ["ansible-doc", "-j", module],
            capture_output=True,
            text=True
        )
        if result.returncode == 0:
            data = json.loads(result.stdout)
            reference[module] = data[module]
    except Exception as e:
        print(f"Error documenting {module}: {e}", file=sys.stderr)

with open("module_reference.json", "w") as f:
    json.dump(reference, f, indent=2)

print("JSON reference created: module_reference.json")
PYTHON
}

create_json_reference
```

---

### Q9: Explain how you would validate that all modules used in playbooks are properly documented.

**Answer:**

```bash
#!/bin/bash
# Validation script for playbook modules

validate_playbook_modules() {
  local playbook_file=$1
  local errors=0
  
  echo "Validating modules in: $playbook_file"
  echo "======================================="
  
  # Extract all module names from playbook
  modules=$(grep -oE "ansible\.\w+\.\w+|\w+:" "$playbook_file" | \
            grep -oE "ansible\.\w+\.\w+" | sort -u)
  
  # Also check for legacy module names
  legacy=$(grep -oE "^\s+- \w+:" "$playbook_file" | \
           sed 's/.*- //' | sed 's/:.*/' | sort -u)
  
  all_modules="$modules $legacy"
  
  for module in $all_modules; do
    # Skip common keywords
    [[ "$module" == "hosts" || "$module" == "tasks" || "$module" == "name" ]] && continue
    
    # Check if module is documented
    if ansible-doc "$module" > /dev/null 2>&1; then
      echo "✓ $module - OK"
    else
      echo "✗ $module - MISSING/UNDOCUMENTED"
      ((errors++))
    fi
  done
  
  if [ $errors -eq 0 ]; then
    echo -e "\nAll modules are properly documented!"
    return 0
  else
    echo -e "\nFound $errors undocumented modules!"
    return 1
  fi
}

# Function to check for deprecated modules
check_deprecated() {
  local playbook_file=$1
  
  echo "Checking for deprecated modules..."
  
  grep -oE "ansible\.\w+\.\w+" "$playbook_file" | sort -u | while read module; do
    if ansible-doc "$module" 2>/dev/null | grep -qi "deprecated"; then
      echo "WARNING: $module is deprecated"
      ansible-doc "$module" | grep -A 5 "DEPRECATED"
    fi
  done
}

# Usage
validate_playbook_modules "playbook.yml"
check_deprecated "playbook.yml"
```

---

### Q10: Design a system to track module usage across all your playbooks.

**Answer:**

```bash
#!/bin/bash
# Module usage tracking system

# Create module usage database
create_usage_database() {
  local playbook_dir=$1
  local db_file="module_usage.json"
  
  python3 << PYTHON
import json
import os
import re
from pathlib import Path
from collections import defaultdict

playbook_dir = "$playbook_dir"
usage_db = defaultdict(list)

# Scan all playbooks
for root, dirs, files in os.walk(playbook_dir):
    for file in files:
        if file.endswith(('.yml', '.yaml')):
            filepath = os.path.join(root, file)
            
            with open(filepath, 'r') as f:
                content = f.read()
                
                # Find all modules
                modules = re.findall(r'ansible\.\w+\.\w+', content)
                
                for module in set(modules):
                    usage_db[module].append(filepath)

# Generate report
usage_report = {
    mod: {
        'count': len(files),
        'files': files
    }
    for mod, files in sorted(usage_db.items())
}

with open('$db_file', 'w') as f:
    json.dump(usage_report, f, indent=2)

# Print summary
print("Module Usage Summary")
print("===================")
for module, info in sorted(usage_report.items(), key=lambda x: x[1]['count'], reverse=True):
    print(f"{module}: used in {info['count']} playbooks")
PYTHON
}

# Analyze usage patterns
analyze_usage() {
  local db_file=$1
  
  python3 << 'PYTHON'
import json

with open('module_usage.json', 'r') as f:
    usage = json.load(f)

# Find most used modules
print("Top 10 Most Used Modules")
print("========================")
sorted_modules = sorted(
    usage.items(),
    key=lambda x: x[1]['count'],
    reverse=True
)[:10]

for module, info in sorted_modules:
    print(f"{module}: {info['count']} uses")

# Find rarely used modules
print("\nRarely Used Modules (used once)")
print("===============================")
for module, info in usage.items():
    if info['count'] == 1:
        print(f"{module}: {info['files'][0]}")
PYTHON
}

# Check for undocumented modules
find_undocumented() {
  local db_file=$1
  
  echo "Checking for undocumented modules..."
  
  python3 << 'PYTHON'
import json
import subprocess

with open('module_usage.json', 'r') as f:
    usage = json.load(f)

undocumented = []

for module in usage.keys():
    result = subprocess.run(
        ['ansible-doc', module],
        capture_output=True,
        text=True
    )
    if result.returncode != 0:
        undocumented.append(module)

if undocumented:
    print("Undocumented modules found:")
    for module in undocumented:
        print(f"  - {module}")
else:
    print("All used modules are documented!")
PYTHON
}

# Usage
create_usage_database "/path/to/playbooks"
analyze_usage "module_usage.json"
find_undocumented "module_usage.json"
```

---

### Q11: How would you integrate `ansible-doc` checks into your CI/CD pipeline?

**Answer:**

```yaml
# .gitlab-ci.yml or GitHub Actions workflow

gitlab_ci_example:
  image: ansible/ansible:latest
  script:
    - |
      #!/bin/bash
      set -e
      
      echo "Validating Ansible Playbooks..."
      
      # Find all playbooks
      for playbook in $(find . -name "*.yml" -o -name "*.yaml"); do
        echo "Checking $playbook..."
        
        # Extract modules
        modules=$(grep -oE 'ansible\.\w+\.\w+' "$playbook" | sort -u)
        
        # Validate each module
        for module in $modules; do
          if ! ansible-doc "$module" > /dev/null 2>&1; then
            echo "ERROR: Module $module not documented"
            exit 1
          fi
        done
        
        # Check for deprecated modules
        if grep -q "DEPRECATED" <(ansible-doc -j "$module" 2>/dev/null); then
          echo "WARNING: Deprecated module found"
        fi
      done
      
      echo "All modules validated successfully!"
```

GitHub Actions version:
```yaml
# .github/workflows/validate-playbooks.yml

name: Validate Playbooks

on: [push, pull_request]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Install Ansible
        run: pip install ansible
      
      - name: Validate modules
        run: |
          for playbook in $(find . -name "*.yml" -o -name "*.yaml"); do
            echo "Checking $playbook..."
            
            modules=$(grep -oE 'ansible\.\w+\.\w+' "$playbook" | sort -u)
            
            for module in $modules; do
              if ! ansible-doc "$module" > /dev/null 2>&1; then
                echo "ERROR: Module $module not found"
                exit 1
              fi
            done
          done
```

---

## Advanced Level Questions

### Q12: How would you create an advanced module documentation system with search capabilities and version tracking?

**Answer:**

```python
#!/usr/bin/env python3
"""
Advanced Module Documentation System
"""

import json
import subprocess
import sqlite3
from pathlib import Path
from datetime import datetime
from typing import Dict, List, Optional

class ModuleDocSystem:
    def __init__(self, db_path: str = "module_docs.db"):
        self.db_path = db_path
        self.init_database()
    
    def init_database(self):
        """Initialize SQLite database"""
        conn = sqlite3.connect(self.db_path)
        cursor = conn.cursor()
        
        # Create tables
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS modules (
                id INTEGER PRIMARY KEY,
                name TEXT UNIQUE,
                description TEXT,
                version_added TEXT,
                deprecated BOOLEAN,
                collection TEXT,
                last_updated TIMESTAMP
            )
        ''')
        
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS parameters (
                id INTEGER PRIMARY KEY,
                module_id INTEGER,
                param_name TEXT,
                required BOOLEAN,
                type TEXT,
                default TEXT,
                FOREIGN KEY(module_id) REFERENCES modules(id)
            )
        ''')
        
        cursor.execute('''
            CREATE TABLE IF NOT EXISTS return_values (
                id INTEGER PRIMARY KEY,
                module_id INTEGER,
                return_name TEXT,
                type TEXT,
                description TEXT,
                FOREIGN KEY(module_id) REFERENCES modules(id)
            )
        ''')
        
        conn.commit()
        conn.close()
    
    def import_module_docs(self, module_name: str):
        """Import module documentation into database"""
        try:
            result = subprocess.run(
                ['ansible-doc', '-j', module_name],
                capture_output=True,
                text=True,
                check=True
            )
            
            data = json.loads(result.stdout)
            module_data = data[module_name]
            
            conn = sqlite3.connect(self.db_path)
            cursor = conn.cursor()
            
            # Insert module
            cursor.execute('''
                INSERT OR REPLACE INTO modules 
                (name, description, version_added, deprecated, last_updated)
                VALUES (?, ?, ?, ?, ?)
            ''', (
                module_name,
                module_data.get('description', ''),
                module_data.get('version_added', ''),
                module_data.get('deprecated', False),
                datetime.now()
            ))
            
            module_id = cursor.lastrowid
            
            # Insert parameters
            options = module_data.get('options', {})
            for param_name, param_info in options.items():
                cursor.execute('''
                    INSERT INTO parameters 
                    (module_id, param_name, required, type, default)
                    VALUES (?, ?, ?, ?, ?)
                ''', (
                    module_id,
                    param_name,
                    param_info.get('required', False),
                    param_info.get('type', ''),
                    str(param_info.get('default', ''))
                ))
            
            # Insert return values
            returns = module_data.get('return', {})
            for return_name, return_info in returns.items():
                cursor.execute('''
                    INSERT INTO return_values 
                    (module_id, return_name, type, description)
                    VALUES (?, ?, ?, ?)
                ''', (
                    module_id,
                    return_name,
                    return_info.get('type', ''),
                    return_info.get('description', '')
                ))
            
            conn.commit()
            conn.close()
            
            return True
        except Exception as e:
            print(f"Error importing {module_name}: {e}")
            return False
    
    def search_modules(self, keyword: str) -> List[str]:
        """Search for modules by keyword"""
        conn = sqlite3.connect(self.db_path)
        cursor = conn.cursor()
        
        cursor.execute('''
            SELECT name FROM modules 
            WHERE name LIKE ? OR description LIKE ?
        ''', (f'%{keyword}%', f'%{keyword}%'))
        
        results = [row[0] for row in cursor.fetchall()]
        conn.close()
        
        return results
    
    def get_module_info(self, module_name: str) -> Dict:
        """Get detailed module information"""
        conn = sqlite3.connect(self.db_path)
        cursor = conn.cursor()
        
        # Get module info
        cursor.execute(
            'SELECT * FROM modules WHERE name = ?',
            (module_name,)
        )
        module = cursor.fetchone()
        
        if not module:
            return None
        
        module_id = module[0]
        
        # Get parameters
        cursor.execute(
            'SELECT param_name, required, type FROM parameters WHERE module_id = ?',
            (module_id,)
        )
        parameters = cursor.fetchall()
        
        # Get return values
        cursor.execute(
            'SELECT return_name, type, description FROM return_values WHERE module_id = ?',
            (module_id,)
        )
        returns = cursor.fetchall()
        
        conn.close()
        
        return {
            'name': module[1],
            'description': module[2],
            'version_added': module[3],
            'deprecated': module[4],
            'parameters': parameters,
            'return_values': returns
        }
    
    def find_compatible_modules(self, ansible_version: str) -> List[str]:
        """Find modules compatible with specific Ansible version"""
        conn = sqlite3.connect(self.db_path)
        cursor = conn.cursor()
        
        cursor.execute('''
            SELECT name FROM modules 
            WHERE version_added <= ? OR version_added IS NULL
            ORDER BY name
        ''', (ansible_version,))
        
        results = [row[0] for row in cursor.fetchall()]
        conn.close()
        
        return results
    
    def find_deprecated_modules(self) -> List[str]:
        """Find all deprecated modules"""
        conn = sqlite3.connect(self.db_path)
        cursor = conn.cursor()
        
        cursor.execute('SELECT name FROM modules WHERE deprecated = TRUE')
        
        results = [row[0] for row in cursor.fetchall()]
        conn.close()
        
        return results

# Usage example
if __name__ == "__main__":
    system = ModuleDocSystem()
    
    # Import common modules
    common_modules = ['copy', 'file', 'template', 'apt', 'yum', 'service', 'user']
    for module in common_modules:
        system.import_module_docs(module)
    
    # Search
    results = system.search_modules('file')
    print(f"Search results for 'file': {results}")
    
    # Get info
    info = system.get_module_info('copy')
    print(json.dumps(info, indent=2))
    
    # Find compatible
    compatible = system.find_compatible_modules('2.13')
    print(f"Modules compatible with 2.13: {compatible}")
```

---

### Q13: Create a solution for detecting breaking changes between Ansible versions in your playbooks.

**Answer:**

```python
#!/usr/bin/env python3
"""
Breaking Changes Detector
"""

import json
import subprocess
import sys
from typing import Dict, List, Tuple

class BreakingChangeDetector:
    def __init__(self, old_version: str, new_version: str):
        self.old_version = old_version
        self.new_version = new_version
        self.deprecated_params = {}
        self.removed_params = {}
        self.changed_defaults = {}
    
    def get_module_docs(self, module_name: str, version: str = None) -> Dict:
        """Get module documentation"""
        try:
            cmd = ['ansible-doc', '-j', module_name]
            result = subprocess.run(
                cmd,
                capture_output=True,
                text=True,
                check=True
            )
            return json.loads(result.stdout)[module_name]
        except Exception as e:
            print(f"Error getting docs for {module_name}: {e}")
            return {}
    
    def detect_deprecated_parameters(self, module_name: str) -> List[str]:
        """Find deprecated parameters in module"""
        docs = self.get_module_docs(module_name)
        deprecated = []
        
        for param_name, param_info in docs.get('options', {}).items():
            if param_info.get('deprecated'):
                deprecated.append({
                    'parameter': param_name,
                    'reason': param_info.get('deprecated', {}).get('why', ''),
                    'version': param_info.get('deprecated', {}).get('version', '')
                })
        
        return deprecated
    
    def detect_default_changes(self, module_name: str) -> List[Dict]:
        """Detect changes in default values"""
        docs = self.get_module_docs(module_name)
        changes = []
        
        for param_name, param_info in docs.get('options', {}).items():
            old_default = param_info.get('default')
            # You would compare with old version docs here
            # This is simplified example
        
        return changes
    
    def analyze_playbook(self, playbook_path: str) -> Dict:
        """Analyze playbook for breaking changes"""
        report = {
            'deprecated_parameters': [],
            'removed_modules': [],
            'changed_defaults': [],
            'warnings': []
        }
        
        with open(playbook_path, 'r') as f:
            content = f.read()
        
        # Extract modules
        import re
        modules = set(re.findall(r'ansible\.\w+\.\w+', content))
        
        for module in modules:
            deprecated = self.detect_deprecated_parameters(module)
            if deprecated:
                report['deprecated_parameters'].extend(
                    [{'module': module, **d} for d in deprecated]
                )
        
        return report

# Usage
detector = BreakingChangeDetector('2.13', '2.14')
report = detector.analyze_playbook('playbook.yml')
print(json.dumps(report, indent=2))
```

---

## Scenario-Based Questions

### Q14: Scenario - You're onboarding a new team member. Create a training guide for `ansible-doc`.

**Answer:**

```markdown
# Ansible-Doc Training Guide for New Team Members

## Day 1: Basics

### Learning Objectives
- Understand what ansible-doc is
- Know basic command syntax
- Learn common modules used by team

### Exercises

#### Exercise 1.1: View a Module
```bash
# View the copy module
ansible-doc copy

# Questions to answer:
# 1. What is the module for?
# 2. What are the main parameters?
# 3. What are the return values?
```

#### Exercise 1.2: Get a Quick Template
```bash
# Get YAML snippet for file module
ansible-doc -s file

# Copy and modify the output to create your first task
```

#### Exercise 1.3: Search for Modules
```bash
# Find all package management modules
ansible-doc -l | grep -i package

# How many did you find?
```

## Day 2: Intermediate Usage

### Learning Objectives
- Extract information programmatically
- Work with JSON output
- Search effectively

### Exercises

#### Exercise 2.1: JSON Parsing
```bash
# Get module info as JSON
ansible-doc -j copy | python3 -m json.tool

# Extract just the description
ansible-doc -j copy | jq '.copy.description'

# Get all parameter names
ansible-doc -j copy | jq '.copy.options | keys'
```

#### Exercise 2.2: Create a Reference
```bash
# Create documentation for your team's most-used modules
for mod in copy file template service user; do
  echo "## $mod" >> my_reference.md
  ansible-doc -s "$mod" >> my_reference.md
  echo "" >> my_reference.md
done
```

## Day 3: Advanced

### Learning Objectives
- Integrate ansible-doc into workflow
- Create automation using ansible-doc
- Problem-solving

### Project: Module Compatibility Checker
```bash
# Create a script that:
# 1. Scans playbooks for modules
# 2. Checks if each module is documented
# 3. Reports any missing or deprecated modules
```

## Assessment

### Quiz Questions
1. How would you find all modules containing "user" in their name?
2. What option shows YAML template?
3. How do you get JSON output?
4. How would you document a filter plugin?
5. What does the `-t` option do?

### Hands-On Project
Create a script that generates HTML documentation for all modules used in your team's playbooks.
```

---

### Q15: Scenario - Your company is migrating from Ansible 2.13 to 2.15. Create a migration checklist.

**Answer:**

```bash
#!/bin/bash
# Ansible Migration Checker (2.13 -> 2.15)

cat > migration_checklist.md << 'EOF'
# Ansible 2.13 to 2.15 Migration Checklist

## Phase 1: Audit Current State
- [ ] Inventory all playbooks
- [ ] Extract all modules used
- [ ] Check which collections are installed

## Phase 2: Identify Breaking Changes
- [ ] Check for deprecated modules
- [ ] Find deprecated parameters
- [ ] Review changed default values

## Phase 3: Test and Validate
- [ ] Run playbooks against test environment
- [ ] Validate module behavior
- [ ] Check return values handling

## Phase 4: Documentation Update
- [ ] Update playbook documentation
- [ ] Train team on new features
- [ ] Create migration guide
EOF

# Script to execute checklist
execute_audit() {
  echo "Running Ansible Migration Audit..."
  
  # Find all playbooks
  playbooks=$(find . -name "*.yml" -o -name "*.yaml")
  
  # Extract all modules
  echo "=== Modules Used ===" 
  all_modules=""
  for playbook in $playbooks; do
    modules=$(grep -oE "ansible\.\w+\.\w+" "$playbook" | sort -u)
    all_modules="$all_modules $modules"
  done
  
  unique_modules=$(echo "$all_modules" | tr ' ' '\n' | sort -u)
  
  echo "Found modules:"
  echo "$unique_modules"
  
  # Check each module for deprecation
  echo -e "\n=== Deprecation Status ==="
  while IFS= read -r module; do
    if [ -n "$module" ]; then
      status=$(ansible-doc "$module" 2>/dev/null | grep -i "deprecated" | head -1)
      if [ -n "$status" ]; then
        echo "⚠️  $module: $status"
      else
        echo "✓ $module: OK"
      fi
    fi
  done <<< "$unique_modules"
  
  # Generate report
  echo -e "\n=== Migration Report ===" > migration_report.txt
  echo "Generated: $(date)" >> migration_report.txt
  echo "Total unique modules: $(echo "$unique_modules" | wc -w)" >> migration_report.txt
  
  echo "Report saved to migration_report.txt"
}

execute_audit
```

---

## Problem-Solving Questions

### Q16: You're getting an error "Module not found" when trying to document a module. How would you troubleshoot?

**Answer:**

```bash
#!/bin/bash
# Module troubleshooting script

troubleshoot_missing_module() {
  local module=$1
  
  echo "Troubleshooting missing module: $module"
  echo "======================================="
  
  # Step 1: Check if module exists locally
  echo -e "\n1. Checking if module exists..."
  if ansible-doc "$module" 2>&1 | grep -q "not found"; then
    echo "❌ Module $module not found"
  else
    echo "✓ Module found"
    return 0
  fi
  
  # Step 2: Check if it's a collection module
  echo -e "\n2. Checking if it's a collection module..."
  collection=$(echo "$module" | cut -d. -f1-2)
  echo "Possible collection: $collection"
  ansible-galaxy collection list | grep -i "$collection"
  
  # Step 3: List installed collections
  echo -e "\n3. Installed collections:"
  ansible-galaxy collection list | head -20
  
  # Step 4: Try to install collection
  echo -e "\n4. Attempting to install collection..."
  if [[ "$module" == community.* ]]; then
    ansible-galaxy collection install community.general
  elif [[ "$module" == ansible.* ]]; then
    echo "Core module - should be included with ansible"
  fi
  
  # Step 5: Verify installation
  echo -e "\n5. Verifying after installation..."
  if ansible-doc "$module" > /dev/null 2>&1; then
    echo "✓ Module found after installation"
  else
    echo "❌ Still not found - may need to reinstall Ansible"
  fi
}

troubleshoot_missing_module "community.general.my_module"
```

---

### Q17: How would you handle a situation where different team members are using different Ansible versions?

**Answer:**

```bash
#!/bin/bash
# Version compatibility management

create_version_matrix() {
  # Document which modules are available in which versions
  
  python3 << 'PYTHON'
import json
import subprocess

versions = {
    '2.13': '/path/to/ansible-2.13',
    '2.14': '/path/to/ansible-2.14',
    '2.15': '/path/to/ansible-2.15'
}

compatibility_matrix = {}

modules_to_check = ['copy', 'file', 'apt', 'template', 'service']

for module in modules_to_check:
    compatibility_matrix[module] = {}
    
    for version, path in versions.items():
        # Check module availability
        result = subprocess.run(
            ['ansible-doc', module],
            capture_output=True,
            text=True,
            env={**os.environ, 'PATH': f'{path}/bin:{os.environ["PATH"]}'}
        )
        
        compatibility_matrix[module][version] = result.returncode == 0

# Create compatibility report
with open('compatibility_matrix.json', 'w') as f:
    json.dump(compatibility_matrix, f, indent=2)

# Print summary
print("Module Compatibility Matrix")
print("===========================")
for module, versions in compatibility_matrix.items():
    print(f"{module}:")
    for version, available in versions.items():
        status = "✓" if available else "✗"
        print(f"  {version}: {status}")
PYTHON
}

# Create Docker environments for testing
create_test_environments() {
  cat > docker-compose.yml << 'EOF'
version: '3'
services:
  ansible-2.13:
    image: ansible/ansible:2.13
    volumes:
      - ./playbooks:/playbooks
    
  ansible-2.14:
    image: ansible/ansible:2.14
    volumes:
      - ./playbooks:/playbooks
    
  ansible-2.15:
    image: ansible/ansible:2.15
    volumes:
      - ./playbooks:/playbooks
EOF

  echo "Docker environments created. Run: docker-compose up"
}

# Validate playbook compatibility
validate_compatibility() {
  local playbook=$1
  
  echo "Validating playbook across versions..."
  
  docker-compose run --rm ansible-2.13 ansible-playbook --syntax-check /playbooks/$playbook
  docker-compose run --rm ansible-2.14 ansible-playbook --syntax-check /playbooks/$playbook
  docker-compose run --rm ansible-2.15 ansible-playbook --syntax-check /playbooks/$playbook
}

create_version_matrix
create_test_environments
```

---

## Summary of Key Concepts

### Essential Commands
```bash
ansible-doc copy              # View docs
ansible-doc -l               # List all
ansible-doc -s copy          # Snippet
ansible-doc -j copy          # JSON
ansible-doc -F user          # Search
ansible-doc -t filter upper  # Plugin docs
```

### Best Practices
1. **Always check documentation** before using a module
2. **Use snippets** for quick task creation
3. **Validate playbooks** using ansible-doc
4. **Track versions** for compatibility
5. **Automate documentation** processes
6. **Keep team updated** on changes

### Interview Readiness
- Know basic syntax and options
- Understand JSON output parsing
- Can troubleshoot module issues
- Can create automation scripts
- Can design systems around ansible-doc
- Understand version compatibility

EOF
```

---

## Final Tips for Interview Success

1. **Be practical**: Show real-world usage examples
2. **Be thorough**: Consider edge cases and error handling
3. **Be knowledgeable**: Understand both basic and advanced usage
4. **Demonstrate scripting**: Show how to automate ansible-doc usage
5. **Stay current**: Know about collections and modern Ansible

**Good luck with your interview!**
