# Ansible Plugins & Collections: Quick Reference Card

## PLUGINS vs COLLECTIONS - Quick Comparison

```
┌─────────────────────────────────────────────────────────────┐
│ PLUGINS                                                     │
├─────────────────────────────────────────────────────────────┤
│ What: Small tools that extend Ansible's capabilities       │
│ Purpose: Transform data, test conditions, get data, etc.   │
│ Usage: In your playbook tasks                              │
│ Types: Filter, Test, Lookup, Callback, Inventory, etc.    │
│ Location: Built-in or ~/.ansible/plugins/                 │
│ Example: {{ value | upper }}                               │
│ Installation: Usually automatic or in collection           │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ COLLECTIONS                                                 │
├─────────────────────────────────────────────────────────────┤
│ What: Packages containing modules, plugins, roles           │
│ Purpose: Organize related functionality                    │
│ Usage: In your playbooks as complete packages             │
│ Contents: Modules + Plugins + Roles + Docs                 │
│ Location: ~/.ansible/collections/ansible_collections/     │
│ Example: amazon.aws, community.docker                      │
│ Installation: ansible-galaxy collection install <name>    │
└─────────────────────────────────────────────────────────────┘

RELATIONSHIP:
Plugins are INSIDE Collections
Collections are COLLECTIONS OF Plugins + Modules
```

---

## PLUGINS - The 4 Most Important

### 1. FILTER PLUGINS (Transform Data)

```yaml
# Purpose: Transform input → output

# SYNTAX:
{{ value | filter_name }}
{{ value | filter_name(arg) }}

# COMMON FILTERS:
upper             {{ 'hello' | upper }} → "HELLO"
lower             {{ 'HELLO' | lower }} → "hello"
capitalize        {{ 'hello' | capitalize }} → "Hello"
replace           {{ 'hello' | replace('l', 'L') }} → "heLLo"
length            {{ 'hello' | length }} → 5
default           {{ undefined | default('value') }} → "value"
join              {{ ['a', 'b'] | join(',') }} → "a,b"
split             {{ 'a,b,c' | split(',') }} → ['a','b','c']
sort              {{ [3,1,2] | sort }} → [1,2,3]
unique            {{ [1,1,2] | unique }} → [1,2]
min/max           {{ [1,5,3] | max }} → 5
sum               {{ [1,2,3] | sum }} → 6
to_json           {{ data | to_json }}
from_json         {{ '{}' | from_json }}
to_yaml           {{ data | to_yaml }}
from_yaml         {{ '{}' | from_yaml }}
abs               {{ -5 | abs }} → 5
round             {{ 3.7 | round }} → 4

# CHAINING (Piping):
{{ 'hello world' | upper | replace(' ', '_') }} → "HELLO_WORLD"

# REAL EXAMPLE:
- name: Process data
  set_fact:
    processed: "{{ raw_data | lower | split(',') | unique | sort }}"
```

### 2. TEST PLUGINS (Test Conditions)

```yaml
# Purpose: Return True/False for conditions

# SYNTAX:
when: value is test_name
when: value is not test_name

# COMMON TESTS:
defined           when: my_var is defined
undefined         when: undefined_var is undefined
file              when: '/etc/passwd' is file
directory         when: '/etc' is directory
exists            when: '/some/path' is exists
number            when: 42 is number
string            when: 'hello' is string
iterable          when: [1,2,3] is iterable
mapping           when: {a: 1} is mapping
equalto           when: my_var is equalto(5)
greater_than      when: 10 is greater_than(5)
less_than         when: 3 is less_than(5)
in                when: 'a' is in(['a', 'b'])
regex             when: 'hello' is regex('^he')
search            when: 'hello' is search('ell')

# REAL EXAMPLE:
tasks:
  - name: Process file
    copy:
      src: config.txt
      dest: /etc/config.txt
    when: '/etc' is directory

  - name: Set default
    set_fact:
      port: 8080
    when: port is undefined
```

### 3. LOOKUP PLUGINS (Get External Data)

```yaml
# Purpose: Retrieve data from external sources

# SYNTAX:
{{ lookup('plugin_name', 'argument') }}
{{ query('plugin_name', 'argument') }}

# COMMON LOOKUPS:
file              {{ lookup('file', '/path/to/file') }}
env               {{ lookup('env', 'PATH') }}
password          {{ lookup('password', '/tmp/pw') }}
csv               {{ lookup('csvfile', 'key file=data.csv') }}
lines             {{ lookup('lines', 'cat /etc/hosts') }}
random_choice     {{ lookup('random_choice', 'a', 'b', 'c') }}
sequence          {{ lookup('sequence', 'start=1 end=10') }}
dict              {{ lookup('dict', 'key_name') }}

# REAL EXAMPLES:
- name: Load secret from file
  vars:
    secret: "{{ lookup('file', '/etc/secret.key') }}"
  debug: msg="{{ secret }}"

- name: Use environment variable
  vars:
    api_key: "{{ lookup('env', 'API_KEY') }}"
  uri:
    url: https://api.example.com
    headers:
      Authorization: "Bearer {{ api_key }}"

- name: Generate password
  user:
    name: appuser
    password: "{{ lookup('password', '/etc/pw.txt') }}"
```

### 4. CALLBACK PLUGINS (Handle Output)

```yaml
# Purpose: Format how results are displayed

# CONFIGURATION (ansible.cfg):
[defaults]
callback_whitelist = json,yaml,minimal

# COMMON CALLBACKS:
json              Shows output as JSON
yaml              Shows output as YAML
minimal           Minimal output
debug             Detailed debug output
default           Standard Ansible output

# USAGE:
# Run with callback:
ansible-playbook playbook.yml -e callback_plugin=json
```

---

## COLLECTIONS - Quick Start

### Finding Collections

```bash
# Search
ansible-galaxy collection search docker

# Browse online
# https://galaxy.ansible.com/

# List installed
ansible-galaxy collection list
```

### Installing Collections

```bash
# Single collection
ansible-galaxy collection install amazon.aws

# From requirements file
ansible-galaxy collection install -r requirements.yml

# Specific version
ansible-galaxy collection install amazon.aws:1.0.0

# With upgrade
ansible-galaxy collection install --upgrade amazon.aws

# requirements.yml format:
collections:
  - name: amazon.aws
    version: ">=1.0.0"
  - name: community.docker
  - name: community.kubernetes
```

### Using Collections in Playbooks

```yaml
# Method 1: FQCN (Fully Qualified Collection Name)
---
- hosts: localhost
  tasks:
    - amazon.aws.ec2:
        image_id: ami-12345
    
    - community.docker.docker_container:
        name: web
        image: nginx

# Method 2: Collections declaration
---
- hosts: localhost
  collections:
    - amazon.aws
    - community.docker
  
  tasks:
    - ec2:
        image_id: ami-12345
    
    - docker_container:
        name: web

# Pattern: namespace.collection.module
# Example: amazon.aws.ec2
#          ↑       ↑   ↑
#     namespace  name module
```

---

## Popular Collections (What to Know)

### Cloud

```
amazon.aws            AWS services (EC2, S3, RDS, etc.)
microsoft.azure       Azure services (VMs, Storage, etc.)
google.cloud          Google Cloud services

Install:
ansible-galaxy collection install amazon.aws
```

### Containers

```
community.docker      Docker (containers, images, networks)
community.kubernetes  Kubernetes (pods, deployments, services)

Install:
ansible-galaxy collection install community.docker
ansible-galaxy collection install community.kubernetes
```

### General

```
community.general     Utilities (mail, slack, databases, etc.)
ansible.builtin       Core Ansible (copy, file, apt, yum, etc.)

Install:
ansible-galaxy collection install community.general
```

### Network

```
cisco.ios             Cisco IOS devices
arista.eos            Arista EOS devices
juniper.junos         Juniper devices

Install:
ansible-galaxy collection install cisco.ios
```

---

## PLUGINS - Command Reference

```bash
# List plugins by type
ansible-doc -l -t filter          # All filters
ansible-doc -l -t test            # All tests
ansible-doc -l -t lookup          # All lookups
ansible-doc -l -t callback        # All callbacks

# Get help for specific plugin
ansible-doc -t filter upper       # How to use 'upper' filter
ansible-doc -t test file          # How to use 'file' test
ansible-doc -t lookup file        # How to use 'file' lookup

# Search for plugins
ansible-doc -l -t filter | grep string
ansible-doc -l -t test | grep file

# View plugin documentation
ansible-doc ansible.builtin.copy  # Even for modules!
```

---

## COLLECTIONS - Command Reference

```bash
# SEARCH
ansible-galaxy collection search docker
ansible-galaxy collection search --author amazon

# INSTALL
ansible-galaxy collection install amazon.aws
ansible-galaxy collection install amazon.aws:1.0.0
ansible-galaxy collection install -r requirements.yml

# LIST
ansible-galaxy collection list
ansible-galaxy collection list amazon.aws

# UPDATE
ansible-galaxy collection install --upgrade amazon.aws

# REMOVE
ansible-galaxy collection delete amazon.aws

# INFO
ansible-galaxy collection list --format=yaml

# DOCUMENTATION
ansible-doc -l -t module -k amazon
ansible-doc amazon.aws.ec2
```

---

## File Locations

```
PLUGINS (Built-in):
/usr/lib/python3.x/site-packages/ansible/plugins/
├── filter_plugins/
├── test_plugins/
├── lookup_plugins/
└── callback_plugins/

PLUGINS (Custom):
~/.ansible/plugins/
├── filter_plugins/
├── test_plugins/
├── lookup_plugins/
└── callback_plugins/

Or: ./plugins/ (in your playbook directory)

COLLECTIONS:
~/.ansible/collections/ansible_collections/
├── amazon/
│   └── aws/
├── community/
│   ├── docker/
│   ├── general/
│   └── kubernetes/
└── microsoft/
    └── azure/
```

---

## Real-World Examples

### Example 1: Transform Data with Filters

```yaml
---
- hosts: localhost
  vars:
    raw_input: "USER,AGE\njohn,25\njane,30"
  tasks:
    - name: Process CSV
      debug:
        msg: >
          {%- set lines = raw_input.split('\n') -%}
          {%- set headers = lines[0].split(',') -%}
          {%- for line in lines[1:] -%}
            {%- set row = line.split(',') -%}
            {{ dict(zip(headers, row)) }}
          {%- endfor -%}
```

### Example 2: Get Secret with Lookup

```yaml
---
- hosts: servers
  tasks:
    - name: Configure app with secret
      template:
        src: config.j2
        dest: /etc/app/config.yml
      vars:
        db_password: "{{ lookup('file', '/etc/secrets/db.pwd') }}"
        api_key: "{{ lookup('env', 'API_KEY') }}"
```

### Example 3: Use AWS Collection

```yaml
---
- hosts: localhost
  collections:
    - amazon.aws
  tasks:
    - name: Create EC2 instance
      ec2:
        image_id: ami-12345678
        instance_type: t2.micro
        region: us-east-1
```

### Example 4: Use Docker Collection

```yaml
---
- hosts: docker_host
  collections:
    - community.docker
  tasks:
    - name: Create container
      docker_container:
        name: web
        image: nginx
        ports:
          - "80:80"
```

---

## Quick Decision Tree

### Need to Transform Data?
→ Use **FILTER PLUGIN**
Example: `{{ value | upper }}`

### Need to Check Condition?
→ Use **TEST PLUGIN**
Example: `when: file is exists`

### Need to Load External Data?
→ Use **LOOKUP PLUGIN**
Example: `{{ lookup('file', '/path') }}`

### Need to Get Many Related Features?
→ Use **COLLECTION**
Example: `amazon.aws` (EC2, S3, RDS, etc.)

### Need to Create Task?
→ Use **MODULE** (in a collection)
Example: `amazon.aws.ec2`

---

## Common Mistakes & How to Avoid Them

```
❌ Mistake: Wrong syntax for filters
{{ value|upper }}  # No spaces

✅ Correct:
{{ value | upper }}  # With spaces

---

❌ Mistake: Module without collection
- ec2:
    image_id: ami-12345

✅ Correct:
- amazon.aws.ec2:
    image_id: ami-12345

---

❌ Mistake: Using old module path
- name: module.name

✅ Correct:
- namespace.collection.module:
    param: value

---

❌ Mistake: Forgetting to install collection
# ansible-playbook playbook.yml
# Error: collection not found

✅ Correct:
ansible-galaxy collection install -r requirements.yml
ansible-playbook playbook.yml

---

❌ Mistake: Wrong test syntax
when: my_file is file  # (Wrong - no FQCN needed)

✅ Correct:
when: my_file is file  # (Already correct!)
```

---

## Troubleshooting Quick Reference

| Problem | Solution |
|---------|----------|
| Collection not found | `ansible-galaxy collection install <name>` |
| Plugin not found | Check collection installed, check ansible.cfg |
| Wrong syntax | Check ansible-doc for correct syntax |
| Module error | Check FQCN is correct (namespace.collection.module) |
| Version conflict | Pin versions in requirements.yml |
| Missing dependencies | Install Python packages (pip install...) |

---

## Essential Commands Cheat Sheet

```bash
# PLUGINS
ansible-doc -l -t filter                  # List filters
ansible-doc -t filter upper               # Help on 'upper'
ansible-doc ansible.builtin.copy          # Help on module

# COLLECTIONS
ansible-galaxy collection search docker   # Find collection
ansible-galaxy collection install aws     # Install collection
ansible-galaxy collection list             # Show installed
ansible-galaxy collection install -r req* # From requirements

# PLAYBOOK WITH COLLECTION
ansible-playbook playbook.yml             # Run normally
ansible-playbook -v playbook.yml          # Verbose output
ansible-playbook --syntax-check playbook  # Check syntax
ansible-playbook --check playbook.yml     # Dry run
```

---

## Key Differences Summary

| Aspect | Plugins | Collections |
|--------|---------|-------------|
| Size | Small | Large |
| Scope | Single function | Multiple functions |
| Install | Automatic/Manual | Manual (ansible-galaxy) |
| Usage | In tasks | Full packages |
| Examples | upper, file, csv | amazon.aws, docker |
| Location | ~/.ansible/plugins/ | ~/.ansible/collections/ |

---

## Remember This!

### For Plugins:
```
Syntax: {{ value | plugin_name(args) }}
Usage: Data transformation in playbooks
Most Common: filters, tests, lookups
```

### For Collections:
```
Syntax: namespace.collection.module_name:
Usage: Complete packages of functionality
Install: ansible-galaxy collection install <name>
```

---

## Learning Path

### Day 1: Plugins
- [ ] Learn 5 common filters (upper, lower, join, split, default)
- [ ] Learn 3 common tests (defined, file, exists)
- [ ] Learn 2 common lookups (file, env)
- [ ] Practice in a playbook

### Day 2: Collections
- [ ] Install amazon.aws collection
- [ ] Install community.docker collection
- [ ] Use modules from collections
- [ ] Check documentation

### Week 1+: Mastery
- [ ] Create custom plugins
- [ ] Build custom collection
- [ ] Integrate in CI/CD
- [ ] Share with team

---

## Final Tips

1. **Always use FQCN** - Be explicit: `namespace.collection.module`
2. **Install from requirements.yml** - Keep track of versions
3. **Check documentation** - Use `ansible-doc` before coding
4. **Test locally first** - Try new collection before production
5. **Update regularly** - Keep collections current
6. **Use filters for transformation** - They're powerful!
7. **Use tests for conditions** - Much cleaner code
8. **Use lookups for external data** - Flexible and dynamic

---

## Quick Links

- Ansible Galaxy: https://galaxy.ansible.com/
- Ansible Collections: https://docs.ansible.com/ansible/latest/collections/
- Filter Plugins: https://docs.ansible.com/ansible/latest/user_guide/playbooks_filters.html
- Test Plugins: https://docs.ansible.com/ansible/latest/user_guide/playbooks_tests.html
- Lookup Plugins: https://docs.ansible.com/ansible/latest/plugins/lookup.html

---

**Print this card and keep it at your desk! 📋**
