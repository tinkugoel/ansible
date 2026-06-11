# Ansible Plugins: Complete Beginner's Guide (From Zero to Hero)

## Table of Contents
1. [What Are Plugins? (The Basics)](#what-are-plugins-the-basics)
2. [Why Do We Need Plugins?](#why-do-we-need-plugins)
3. [Types of Plugins](#types-of-plugins)
4. [How Plugins Work (Under the Hood)](#how-plugins-work-under-the-hood)
5. [Using Plugins in Your Playbooks](#using-plugins-in-your-playbooks)
6. [Real-World Examples](#real-world-examples)
7. [Finding and Installing Plugins](#finding-and-installing-plugins)
8. [Creating Custom Plugins](#creating-custom-plugins)
9. [Troubleshooting Plugins](#troubleshooting-plugins)

---

## What Are Plugins? (The Basics)

### Simple Definition

```
PLUGINS = Tools that extend Ansible's capabilities

Think of Ansible as a car, and plugins are like:
├─ Engine modifications (speed it up)
├─ Extra features (add functionality)
├─ Tools (help you do more)
└─ Accessories (customize it to your needs)
```

### Real-World Analogy

```
Regular Person: "I have tools to build a house"
├─ Hammer, saw, nails
├─ Gets basic work done

Carpenter: "I have tools + specialized equipment"
├─ All the above
├─ Power drill, laser level, stud finder
├─ Can work faster and more precisely

ANSIBLE WITHOUT PLUGINS: Basic automation
ANSIBLE WITH PLUGINS: Powerful, flexible automation
```

### What Plugins Actually Are

```
Plugins = Small Python programs that enhance Ansible

They are:
✓ Code extensions
✓ Extra functionality
✓ Built-in features beyond core modules
✓ Ways to customize how Ansible works
✓ Reusable code snippets
```

### Key Principle

```
Modules = DO things (execute actions)
          Example: Copy files, install packages, start services

Plugins = ENHANCE how Ansible works
          Example: Transform data, filter output, lookup values, handle callbacks
```

---

## Why Do We Need Plugins?

### Problem 1: Data Transformation

```bash
# Problem: You have messy data
variable: "one,two,three"

# Without plugins: How do you split this?
# Answer: Plugins! Use filter plugins to transform data

# With plugins:
{{ variable | split(',') }}
# Result: ['one', 'two', 'three']
```

### Problem 2: Complex Lookups

```bash
# Problem: You need data from external sources
# Where do I get the API key?
# How do I read from a file?
# Where's the password stored?

# Answer: Lookup plugins!
# They retrieve data from various sources

password: "{{ lookup('password', '/path/to/password.txt') }}"
env_var: "{{ lookup('env', 'MY_ENV_VAR') }}"
```

### Problem 3: Controlling Output

```bash
# Problem: You want to handle output differently
# What if something fails?
# How should we process the results?
# Do we need special handling?

# Answer: Callback plugins!
# They handle what happens after tasks run
```

### Problem 4: Conditional Logic

```bash
# Problem: You need complex conditional checks
# Is this a file?
# Does this path exist?
# Is this a valid email?

# Answer: Test plugins!
# They test conditions for your tasks

when: myfile is file
when: mypath is exists
when: email is regex('^[^@]+@[^@]+$')
```

---

## Types of Plugins

### Overview of All Plugin Types

```
Ansible Plugins
├── 1. FILTER PLUGINS
│   ├─ Transform data
│   ├─ Manipulate strings, lists, etc.
│   └─ Example: upper, lower, join, split
│
├── 2. TEST PLUGINS
│   ├─ Test conditions
│   ├─ Return true/false
│   └─ Example: file exists, is defined, is regex
│
├── 3. LOOKUP PLUGINS
│   ├─ Retrieve external data
│   ├─ Get values from files, APIs, databases
│   └─ Example: file, env, password, csv
│
├── 4. CALLBACK PLUGINS
│   ├─ Handle task output/feedback
│   ├─ Show results in custom ways
│   └─ Example: json, yaml, minimal, debug
│
├── 5. INVENTORY PLUGINS
│   ├─ Load inventory from sources
│   ├─ Get hosts from files, APIs, cloud
│   └─ Example: ini, yaml, aws_ec2, csv
│
├── 6. CONNECTION PLUGINS
│   ├─ Define how to connect
│   ├─ Connection method to hosts
│   └─ Example: ssh, local, winrm, paramiko
│
├── 7. VARS PLUGINS
│   ├─ Load variables
│   ├─ Get variables from sources
│   └─ Example: host_group_vars, noop
│
├── 8. SHELL PLUGINS
│   ├─ Define shell type
│   ├─ How to execute commands
│   └─ Example: bash, powershell, cmd
│
├── 9. MODULE PLUGINS
│   ├─ Define actions
│   ├─ What actual tasks do
│   └─ Example: copy, file, user, apt
│
└── 10. CACHE PLUGINS
    ├─ Cache fact data
    ├─ Store information for reuse
    └─ Example: memory, redis, pickle
```

### The 4 Most Important Plugins (For Beginners)

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. FILTER PLUGINS - Transform and manipulate data              │
├─────────────────────────────────────────────────────────────────┤
│ What: Take input → Change it → Give output                     │
│ Example: "hello" | upper → "HELLO"                             │
│ When: Processing variables, formatting data                    │
│ Frequency: Very common, use daily                              │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ 2. TEST PLUGINS - Test conditions (true/false)                 │
├─────────────────────────────────────────────────────────────────┤
│ What: Check if something is true                               │
│ Example: Is this file? Does it exist? Is it defined?           │
│ When: Conditional logic in playbooks                           │
│ Frequency: Very common, use daily                              │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ 3. LOOKUP PLUGINS - Get data from external sources             │
├─────────────────────────────────────────────────────────────────┤
│ What: Retrieve values from files, APIs, env vars               │
│ Example: password from file, env variable value                │
│ When: Loading configuration, secrets                           │
│ Frequency: Common, use weekly                                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│ 4. CALLBACK PLUGINS - Handle output and results                │
├─────────────────────────────────────────────────────────────────┤
│ What: Format how results are displayed                         │
│ Example: Show results in JSON, YAML, or custom format          │
│ When: You want pretty output or custom handling                │
│ Frequency: Used, but less often                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## How Plugins Work (Under the Hood)

### The Lifecycle of a Plugin

```
┌──────────────────────────────────────────────────────────┐
│ PLUGIN EXECUTION FLOW                                    │
├──────────────────────────────────────────────────────────┤
│                                                          │
│ 1. DISCOVERY                                             │
│    Ansible searches for plugins in:                      │
│    ├─ Built-in plugin directories                       │
│    ├─ ~/.ansible/plugins/                               │
│    ├─ Project plugins/ directory                        │
│    └─ Collections plugin directories                    │
│                                                          │
│ 2. LOADING                                               │
│    Ansible loads the plugin code:                       │
│    ├─ Reads the Python file                             │
│    ├─ Parses the code                                   │
│    └─ Registers the plugin                              │
│                                                          │
│ 3. EXECUTION                                             │
│    When you use it in playbook:                         │
│    ├─ Your input is provided                            │
│    ├─ Plugin processes it                               │
│    └─ Result is returned                                │
│                                                          │
│ 4. OUTPUT                                                │
│    Result is used in your task:                         │
│    ├─ Stored in variable                                │
│    ├─ Printed to output                                 │
│    └─ Used in conditions                                │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### Example: Filter Plugin Execution

```
Your Playbook:
┌─────────────────────────────────────────┐
│ - debug:                                │
│     msg: "{{ 'hello' | upper }}"        │
└─────────────────────────────────────────┘
           ↓
    Ansible finds the 'upper' filter plugin
           ↓
    Plugin receives: 'hello'
           ↓
    Plugin processes: converts to uppercase
           ↓
    Plugin returns: 'HELLO'
           ↓
    Output: msg: "HELLO"
```

### Where Plugins Live

```
Ansible Plugin Directories:

Built-in (shipped with Ansible):
/usr/lib/python3.x/site-packages/ansible/plugins/
├── filter_plugins/      ← Filter plugins
├── test_plugins/        ← Test plugins
├── lookup_plugins/      ← Lookup plugins
└── callback_plugins/    ← Callback plugins

Custom (your project):
~/my_ansible_project/
├── plugins/
│   ├── filter_plugins/
│   ├── test_plugins/
│   ├── lookup_plugins/
│   └── callback_plugins/

User home:
~/.ansible/plugins/
├── filter_plugins/
├── test_plugins/
├── lookup_plugins/
└── callback_plugins/
```

---

## Using Plugins in Your Playbooks

### 1. FILTER PLUGINS (Transforming Data)

#### What are they?

```
Filters = Functions that transform input to output

Syntax:
{{ value | filter_name }}
{{ value | filter_name(argument) }}
{{ value | filter_name | another_filter }}
```

#### Built-in Filter Examples

```yaml
---
- hosts: localhost
  gather_facts: no
  vars:
    name: "hello world"
    numbers: [3, 1, 4, 1, 5]
    text: "a,b,c,d"
  tasks:
    # STRING FILTERS
    - debug: msg="{{ name | upper }}"
      # Output: "HELLO WORLD"

    - debug: msg="{{ name | lower }}"
      # Output: "hello world"

    - debug: msg="{{ name | capitalize }}"
      # Output: "Hello world"

    - debug: msg="{{ name | replace('world', 'universe') }}"
      # Output: "hello universe"

    - debug: msg="{{ name | length }}"
      # Output: 11

    # LIST FILTERS
    - debug: msg="{{ numbers | sort }}"
      # Output: [1, 1, 3, 4, 5]

    - debug: msg="{{ numbers | unique }}"
      # Output: [3, 1, 4, 5]

    - debug: msg="{{ numbers | min }}"
      # Output: 1

    - debug: msg="{{ numbers | max }}"
      # Output: 5

    - debug: msg="{{ numbers | sum }}"
      # Output: 14

    # STRING SPLIT/JOIN
    - debug: msg="{{ text | split(',') }}"
      # Output: ['a', 'b', 'c', 'd']

    - debug: msg="{{ text.split(',') | join('-') }}"
      # Output: "a-b-c-d"

    # JSON/YAML
    - debug: msg="{{ data | to_nice_json }}"
      # Convert to formatted JSON

    - debug: msg="{{ data | to_nice_yaml }}"
      # Convert to formatted YAML

    # COMBINING FILTERS (Piping)
    - debug: msg="{{ name | lower | replace(' ', '_') }}"
      # Output: "hello_world"
```

#### Common Use Cases

```yaml
---
- hosts: localhost
  gather_facts: no
  tasks:
    # Use Case 1: Format user input
    - set_fact:
        username: "{{ 'JohnDoe' | lower }}"
        # Result: "johndoe"

    # Use Case 2: Create paths dynamically
    - set_fact:
        config_path: "{{ '/etc/' + app_name | lower + '/config' }}"

    # Use Case 3: Process lists
    - set_fact:
        server_list: "{{ servers | map(attribute='name') | list }}"
        # Extract names from list of dicts

    # Use Case 4: Conditional formatting
    - debug:
        msg: "User: {{ user_data | to_nice_json }}"
      when: verbose | bool

    # Use Case 5: Default values
    - set_fact:
        timeout: "{{ custom_timeout | default(30) }}"
        # Use custom_timeout if defined, else 30
```

### 2. TEST PLUGINS (Testing Conditions)

#### What are they?

```
Tests = Functions that return True or False

Syntax:
when: value is test_name
when: value is not test_name
```

#### Built-in Test Examples

```yaml
---
- hosts: localhost
  gather_facts: yes
  vars:
    my_file: "/etc/passwd"
    my_number: 42
    my_var: "hello"
  tasks:
    # FILE TESTS
    - debug: msg="File exists"
      when: my_file is file
      # True if it's a file

    - debug: msg="Path exists"
      when: my_file is exists
      # True if it exists (file or directory)

    - debug: msg="Is a directory"
      when: "/etc" is directory
      # True if it's a directory

    # VARIABLE TESTS
    - debug: msg="Variable is defined"
      when: my_var is defined
      # True if variable exists

    - debug: msg="Variable is undefined"
      when: undefined_var is undefined
      # True if variable doesn't exist

    - debug: msg="Variable is none"
      when: my_var is none
      # True if variable is None

    # TYPE TESTS
    - debug: msg="Is a number"
      when: my_number is number
      # True if it's a number

    - debug: msg="Is a string"
      when: my_var is string
      # True if it's a string

    - debug: msg="Is iterable"
      when: my_list is iterable
      # True if it's a list or dict

    - debug: msg="Is a dictionary"
      when: my_dict is mapping
      # True if it's a dict

    # COMPARISON TESTS
    - debug: msg="Is equal"
      when: my_number is equalto(42)
      # True if value equals 42

    - debug: msg="Is greater"
      when: my_number is greater_than(40)
      # True if value > 40

    - debug: msg="Is less"
      when: my_number is less_than(50)
      # True if value < 50

    - debug: msg="Is in list"
      when: my_var is in(['hello', 'world'])
      # True if in list

    # STRING TESTS
    - debug: msg="Matches regex"
      when: my_var is regex('^h')
      # True if matches pattern

    - debug: msg="Contains substring"
      when: my_var is search('ell')
      # True if contains substring
```

#### Real-World Examples

```yaml
---
- hosts: webservers
  tasks:
    # Example 1: Check if configuration file exists
    - name: Update config if exists
      copy:
        src: config.txt
        dest: /etc/myapp/config.txt
      when: '/etc/myapp' is directory

    # Example 2: Define default only if not defined
    - name: Set default port
      set_fact:
        port: 8080
      when: port is undefined

    # Example 3: Process files conditionally
    - name: Process valid files
      template:
        src: template.j2
        dest: "{{ item }}"
      loop: "{{ files }}"
      when: item is file

    # Example 4: Conditional based on variable type
    - name: Handle list or single value
      debug:
        msg: "Value is list"
      when: my_value is iterable and my_value is not string

    # Example 5: Validate before processing
    - name: Process only valid emails
      debug:
        msg: "Valid email: {{ email }}"
      when: email is regex('^[^@]+@[^@]+\.[^@]+$')
```

### 3. LOOKUP PLUGINS (Retrieving External Data)

#### What are they?

```
Lookups = Functions that retrieve data from external sources

Syntax:
{{ lookup('plugin_name', 'argument') }}
{{ query('plugin_name', 'argument') }}
```

#### Built-in Lookup Examples

```yaml
---
- hosts: localhost
  gather_facts: no
  tasks:
    # LOOKUP 1: Read file contents
    - debug:
        msg: "{{ lookup('file', '/etc/passwd') }}"
      # Reads entire file content

    # LOOKUP 2: Get environment variable
    - debug:
        msg: "{{ lookup('env', 'PATH') }}"
      # Gets PATH environment variable

    # LOOKUP 3: Generate or read password
    - debug:
        msg: "{{ lookup('password', '/tmp/mypassword') }}"
      # Generates random password or reads if exists

    # LOOKUP 4: CSV file
    - debug:
        msg: "{{ lookup('csvfile', 'key file=/tmp/data.csv') }}"
      # Reads from CSV file

    # LOOKUP 5: Dict lookup
    - debug:
        msg: "{{ lookup('dict', 'key1') }}"
      # Looks up value in dictionary

    # LOOKUP 6: Random number
    - debug:
        msg: "{{ lookup('random_choice', 'rock', 'paper', 'scissors') }}"
      # Randomly selects one

    # LOOKUP 7: Lines from file
    - debug:
        msg: "{{ lookup('lines', 'cat /etc/hostname') }}"
      # Gets lines from command output

    # LOOKUP 8: Sequence (numbers)
    - debug:
        msg: "{{ lookup('sequence', 'start=1 end=5 stride=1') }}"
      # Generates: 1, 2, 3, 4, 5
```

#### Real-World Examples

```yaml
---
- hosts: webservers
  tasks:
    # Example 1: Load secret from secure file
    - name: Configure database
      vars:
        db_password: "{{ lookup('file', '/etc/secrets/db_password') }}"
      template:
        src: database.conf.j2
        dest: /etc/myapp/database.conf

    # Example 2: Get API key from environment
    - name: Call API with key from environment
      uri:
        url: "https://api.example.com/data"
        headers:
          Authorization: "Bearer {{ lookup('env', 'API_KEY') }}"

    # Example 3: Generate secure password if missing
    - name: Setup application user
      user:
        name: appuser
        password: "{{ lookup('password', '/etc/secret_keys/appuser.txt') }}"

    # Example 4: Load configuration from multiple files
    - name: Load environment-specific config
      include_vars:
        file: "{{ lookup('file', '/etc/config/' + environment + '.yml') }}"

    # Example 5: Random selection
    - name: Select random server
      set_fact:
        selected_server: "{{ lookup('random_choice', groups['webservers']) }}"

    # Example 6: Generate sequence
    - name: Create numbered files
      file:
        path: "/tmp/file_{{ item }}"
        state: touch
      loop: "{{ lookup('sequence', 'start=1 end=5') }}"
```

### 4. CALLBACK PLUGINS (Handling Output)

#### What are they?

```
Callbacks = Functions that handle task results and output

They run when:
├─ A task completes
├─ A play starts/ends
├─ An error occurs
└─ Special events happen
```

#### Using Callback Plugins

```bash
# Callback plugins are configured in ansible.cfg:

[defaults]
# Use JSON formatter
callback_whitelist = json

# Use custom callback
callback_whitelist = mycallback

# Enable multiple callbacks
callback_whitelist = json,yaml,minimal
```

#### Built-in Callback Examples

```yaml
# Default callback - shows standard output
Task [task_name] ************
changed: [localhost]

# JSON callback - shows JSON output
{
  "task": "task_name",
  "changed": true,
  "result": {...}
}

# YAML callback - shows YAML output
task: task_name
changed: true
result:
  - ...

# Minimal callback - shows minimal output
[localhost] ok
[localhost] changed
[localhost] failed
```

#### Real-World Usage

```yaml
---
- hosts: localhost
  tasks:
    - name: Task 1
      debug:
        msg: "Hello"

    - name: Task 2
      debug:
        msg: "World"

# Run with custom callback:
# $ ansible-playbook playbook.yml -e ansible_callback_plugin=json

# Output will be formatted as JSON for parsing
```

---

## Real-World Examples

### Example 1: Data Processing Pipeline

```yaml
---
- hosts: localhost
  gather_facts: no
  vars:
    raw_data: "USER,AGE,EMAIL\njohn,25,john@example.com\njane,30,jane@example.com"
  tasks:
    - name: Parse CSV and process
      set_fact:
        processed: |
          {%- set lines = raw_data.split('\n') -%}
          {%- set headers = lines[0].split(',') -%}
          {%- set rows = [] -%}
          {%- for line in lines[1:] -%}
            {%- set row = line.split(',') -%}
            {%- set obj = {} -%}
            {%- for key, val in zip(headers, row) -%}
              {%- set _ = obj.update({key: val}) -%}
            {%- endfor -%}
            {%- set _ = rows.append(obj) -%}
          {%- endfor -%}
          {{ rows }}

    - name: Display processed data
      debug:
        msg: "{{ processed | to_nice_json }}"

# Output:
# [
#   {
#     "USER": "john",
#     "AGE": "25",
#     "EMAIL": "john@example.com"
#   },
#   ...
# ]
```

### Example 2: Configuration with Validation

```yaml
---
- hosts: servers
  tasks:
    # Load configuration
    - name: Load server config
      set_fact:
        config: "{{ lookup('file', '/etc/config.yml') | from_yaml }}"

    # Validate configuration
    - name: Validate configuration
      assert:
        that:
          - config.port is number
          - config.port is range(1, 65535)
          - config.hostname is defined
          - config.hostname | length > 0
        fail_msg: "Invalid configuration"

    # Process if valid
    - name: Apply configuration
      template:
        src: config.j2
        dest: /etc/myapp/config.conf
      when: config is defined
```

### Example 3: Dynamic Inventory Processing

```yaml
---
- hosts: localhost
  tasks:
    # Load list of servers
    - name: Get servers from file
      set_fact:
        servers: "{{ lookup('file', '/tmp/servers.txt').split('\n') }}"

    # Filter and transform
    - name: Process server list
      set_fact:
        prod_servers: "{{ servers | select('contains', 'prod') | list }}"
        dev_servers: "{{ servers | reject('contains', 'prod') | list }}"

    # Create dynamic groups
    - name: Add hosts dynamically
      add_host:
        name: "{{ item }}"
        groups: "{{ 'production' if 'prod' in item else 'development' }}"
      loop: "{{ servers }}"
```

### Example 4: Conditional Logic with Plugins

```yaml
---
- hosts: webservers
  tasks:
    # Get user input from environment
    - name: Read deployment method
      set_fact:
        deploy_method: "{{ lookup('env', 'DEPLOY_METHOD') | default('rolling') }}"

    # Validate and transform
    - name: Validate deployment method
      assert:
        that:
          - deploy_method is in(['rolling', 'blue_green', 'canary'])
        fail_msg: "Invalid deployment method"

    # Execute based on method
    - name: Deploy with selected method
      include_tasks: "deploy_{{ deploy_method }}.yml"
      when: deploy_method is defined and deploy_method != ''
```

---

## Finding and Installing Plugins

### Built-in Plugins (Already Available)

```bash
# List all available filter plugins
ansible-doc -l -t filter

# List all test plugins
ansible-doc -l -t test

# List all lookup plugins
ansible-doc -l -t lookup

# Get help for specific plugin
ansible-doc -t filter upper
ansible-doc -t test file
ansible-doc -t lookup file
```

### Custom Plugins in Your Project

```
Create plugin in your playbook directory:

my_playbook/
├── playbook.yml
└── plugins/
    ├── filter_plugins/
    │   └── my_filter.py
    ├── test_plugins/
    │   └── my_test.py
    └── lookup_plugins/
        └── my_lookup.py

Ansible automatically loads plugins from:
├── ./plugins/ (relative to playbook)
├── ~/.ansible/plugins/
└── /usr/share/ansible/plugins/
```

### Plugins from Collections

```bash
# Plugins are included in collections
# Install a collection:
ansible-galaxy collection install community.general

# Collections include plugins:
/root/.ansible/collections/ansible_collections/community/general/
├── plugins/
│   ├── filter_plugins/
│   ├── test_plugins/
│   ├── lookup_plugins/
│   └── callback_plugins/

# Use collection plugins in playbooks:
{{ value | community.general.filter_name }}
```

### Finding Community Plugins

```bash
# Search Ansible Galaxy
ansible-galaxy search network

# Install from Galaxy
ansible-galaxy collection install community.general

# Browse online
# https://galaxy.ansible.com/
# https://docs.ansible.com/ansible/latest/plugins/
```

---

## Creating Custom Plugins

### Example: Custom Filter Plugin

```python
# plugins/filter_plugins/custom_filters.py

def reverse_string(s):
    """Reverse a string"""
    return s[::-1]

def double_value(n):
    """Double a number"""
    return n * 2

def capitalize_all(items):
    """Capitalize all strings in list"""
    return [item.capitalize() for item in items]

# Register filters
class FilterModule:
    def filters(self):
        return {
            'reverse': reverse_string,
            'double': double_value,
            'capitalize_all': capitalize_all,
        }
```

### Using Custom Filter

```yaml
---
- hosts: localhost
  tasks:
    - debug: msg="{{ 'hello' | reverse }}"
      # Output: "olleh"

    - debug: msg="{{ 5 | double }}"
      # Output: 10

    - debug: msg="{{ ['hello', 'world'] | capitalize_all }}"
      # Output: ['Hello', 'World']
```

### Example: Custom Test Plugin

```python
# plugins/test_plugins/custom_tests.py

def is_even(n):
    """Test if number is even"""
    return n % 2 == 0

def is_valid_port(port):
    """Test if port is valid"""
    try:
        p = int(port)
        return 1 <= p <= 65535
    except:
        return False

def is_palindrome(s):
    """Test if string is palindrome"""
    return s == s[::-1]

# Register tests
class TestModule:
    def tests(self):
        return {
            'even': is_even,
            'valid_port': is_valid_port,
            'palindrome': is_palindrome,
        }
```

### Using Custom Test

```yaml
---
- hosts: localhost
  tasks:
    - debug: msg="Number is even"
      when: 4 is even

    - debug: msg="Port is valid"
      when: 8080 is valid_port

    - debug: msg="String is palindrome"
      when: "racecar" is palindrome
```

### Example: Custom Lookup Plugin

```python
# plugins/lookup_plugins/custom_lookup.py

from ansible.plugins.lookup import LookupBase
from ansible.errors import AnsibleError

class LookupModule(LookupBase):
    def run(self, terms, variables=None, **kwargs):
        """
        Look up values
        
        Usage: {{ lookup('custom', 'argument') }}
        """
        results = []
        
        for term in terms:
            # Process the term
            result = self.process_term(term)
            results.append(result)
        
        return results
    
    def process_term(self, term):
        """Process a single term"""
        # Your custom logic here
        return term.upper()
```

### Using Custom Lookup

```yaml
---
- hosts: localhost
  tasks:
    - debug: msg="{{ lookup('custom', 'hello') }}"
      # Output: "HELLO"
```

---

## Troubleshooting Plugins

### Problem 1: Plugin Not Found

```bash
# Error: "plugin not found"

# Solution 1: Check if plugin exists
ansible-doc -t filter filter_name

# Solution 2: Check plugin path
export ANSIBLE_PLUGINS=~/my_plugins
ansible-playbook playbook.yml

# Solution 3: Install from collection
ansible-galaxy collection install community.general

# Solution 4: Ensure plugin in correct directory
my_plugins/
└── filter_plugins/
    └── my_filter.py
```

### Problem 2: Plugin Syntax Error

```bash
# Error: "Error in filter plugin"

# Solution 1: Check plugin syntax
python3 -m py_compile plugins/filter_plugins/my_filter.py

# Solution 2: Check Ansible plugin format
# Ensure FilterModule class exists and filters() method returns dict

# Solution 3: Test plugin directly
python3
>>> from ansible.plugins.filter import FilterModule
>>> fm = FilterModule()
>>> fm.filters()['my_filter']('test')
```

### Problem 3: Plugin Arguments Wrong

```bash
# Error: "wrong number of arguments"

# Playbook:
{{ value | my_filter }}

# Check plugin definition:
def my_filter(value, arg1, arg2):  # Requires arguments!
    return ...

# Fix:
{{ value | my_filter('arg1', 'arg2') }}
```

### Problem 4: Collection Plugin Not Available

```bash
# Error: "lookup plugin not found"

# Check collections installed
ansible-galaxy collection list

# Install missing collection
ansible-galaxy collection install community.general

# Verify plugin in collection
ls ~/.ansible/collections/ansible_collections/community/general/plugins/
```

### Problem 5: Plugin Import Error

```bash
# Error: "ImportError in plugin"

# Common cause: Python dependency missing

# Solution 1: Install dependency
pip install required_package

# Solution 2: Check Python imports in plugin
import required_module  # Must be installed

# Solution 3: Use try/except
try:
    import optional_module
except ImportError:
    optional_module = None
```

### Debugging Plugins

```bash
# Enable verbose output
ansible-playbook playbook.yml -v

# Show all plugins
ansible-doc -l -t filter | head

# Test plugin in isolation
python3
>>> from ansible.plugins.filter.core import FilterModule
>>> fm = FilterModule()
>>> fm.filters()['upper']('hello')
'HELLO'
```

---

## Plugin Configuration

### ansible.cfg Configuration

```ini
[defaults]
# Enable callback plugins
callback_whitelist = json,yaml

# Add plugin paths
filter_plugins = ./plugins/filter_plugins
test_plugins = ./plugins/test_plugins
lookup_plugins = ./plugins/lookup_plugins

# Set default callback
callback_type = minimal

[inventory]
# Inventory plugins
enable_plugins = ini,yaml,aws_ec2
```

### Environment Variables

```bash
# Set plugin path
export ANSIBLE_FILTER_PLUGINS=~/my_plugins/filter_plugins

# Enable plugins
export ANSIBLE_CALLBACK_WHITELIST=json,yaml

# Set verbosity for debugging
export ANSIBLE_DEBUG=true
```

---

## Summary: Plugin Quick Reference

### Plugin Types at a Glance

| Type | Purpose | Syntax | Example |
|------|---------|--------|---------|
| Filter | Transform data | `\|\| filter` | `\|\| upper` |
| Test | Check condition | `is test` | `is file` |
| Lookup | Get external data | `lookup()` | `lookup('file', ...)` |
| Callback | Handle output | Config file | `callback_whitelist` |
| Inventory | Load inventory | Config file | `aws_ec2` |
| Connection | Connect to hosts | Config file | `ssh` |
| Module | Execute action | `module:` | `copy:` |
| Vars | Load variables | Config file | `host_group_vars` |
| Cache | Cache facts | Config file | `redis` |
| Shell | Execute commands | Config file | `bash` |

### Most Used Filters

```yaml
# String
upper, lower, capitalize, title, reverse, length, join, split

# List
sort, unique, min, max, sum, first, last, map, select, reject

# Dict/JSON
to_json, from_json, to_yaml, from_yaml, to_nice_json

# Math
abs, round

# Default
default, mandatory
```

### Most Used Tests

```yaml
# Files
file, directory, exists, link

# Variables
defined, undefined, none

# Types
string, number, boolean, iterable, mapping

# Comparisons
equalto, lessthan, greaterthan, in

# Strings
regex, search, match
```

### Most Used Lookups

```yaml
file            # Read file
env             # Environment variable
password        # Generate/read password
csv             # CSV file
lines           # Command output
sequence        # Generate sequence
random_choice   # Random selection
dict            # Dictionary lookup
```

---

## Key Takeaways

### What You Now Know

✅ Plugins extend Ansible's capabilities  
✅ There are 10 types of plugins  
✅ 4 most important: filter, test, lookup, callback  
✅ How to use built-in plugins  
✅ How to create custom plugins  
✅ How to troubleshoot plugin issues  
✅ Where to find community plugins  

### What's Next

1. Practice with built-in filters
2. Use tests in your conditionals
3. Lookup values from external sources
4. Create your own custom plugins
5. Explore community collections

---

## Glossary

| Term | Meaning |
|------|---------|
| Plugin | Extension that adds functionality |
| Filter | Transforms input data |
| Test | Returns true/false |
| Lookup | Retrieves external data |
| Callback | Handles output/events |
| Collection | Package of plugins and modules |
| Custom Plugin | Plugin you create yourself |
| FilterModule | Class for custom filters |
| Jinja2 | Templating engine Ansible uses |
| Pipeline | Chaining operations: `\|\| filter1 \|\| filter2` |

---

## Conclusion

Plugins are powerful tools that make Ansible more flexible and capable. Start with built-in filters and tests, then graduate to lookups and callbacks. As you get comfortable, create your own custom plugins to solve specific problems.

**Happy plugin-ing! 🚀**
