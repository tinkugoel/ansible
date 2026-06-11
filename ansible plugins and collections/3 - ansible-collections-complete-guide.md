# Ansible Collections: Complete Beginner's Guide (From Zero to Hero)

## Table of Contents
1. [What Are Collections?](#what-are-collections)
2. [Why Do We Need Collections?](#why-do-we-need-collections)
3. [Collection Structure](#collection-structure)
4. [Finding and Installing Collections](#finding-and-installing-collections)
5. [Using Collections in Playbooks](#using-collections-in-playbooks)
6. [Popular Collections](#popular-collections)
7. [Collection Best Practices](#collection-best-practices)
8. [Creating Custom Collections](#creating-custom-collections)
9. [Troubleshooting Collections](#troubleshooting-collections)

---

## What Are Collections?

### Simple Definition

```
COLLECTIONS = Packages of Ansible content bundled together

Think of it like this:
├─ A single tool (Module/Plugin)
├─ A toolbox (Collection = multiple related tools)
└─ A hardware store (Galaxy = many collections available)

Example:
Single Tool: hammer
Toolbox: carpentry_tools (hammer, saw, nails, wood glue, etc.)
Store: ansible-galaxy (thousands of toolboxes)
```

### Real-World Analogy

```
Before Collections:
├─ AWS modules scattered everywhere
├─ Docker modules here
├─ Kubernetes modules there
└─ Impossible to organize!

After Collections:
├─ amazon.aws (all AWS stuff organized)
├─ community.docker (all Docker stuff organized)
├─ community.kubernetes (all Kubernetes stuff organized)
└─ Everything neatly organized!
```

### What Collections Actually Contain

```
A Collection = Package containing:

├─ MODULES
│  └─ Actual tasks you can run
│
├─ PLUGINS
│  ├─ Filters
│  ├─ Tests
│  ├─ Lookups
│  └─ Callbacks
│
├─ ROLES
│  └─ Reusable automation patterns
│
├─ DOCUMENTATION
│  ├─ Guides
│  ├─ Examples
│  └─ Tutorials
│
└─ METADATA
   ├─ Version info
   ├─ Dependencies
   └─ Compatibility
```

### Collections vs Modules

```
┌──────────────────────────────────────────────┐
│ MODULE                                       │
├──────────────────────────────────────────────┤
│ Single task capability                       │
│ Example: copy, file, apt                    │
│ Syntax: ansible.builtin.copy                │
│ Shipped with Ansible core                   │
└──────────────────────────────────────────────┘

┌──────────────────────────────────────────────┐
│ COLLECTION                                   │
├──────────────────────────────────────────────┤
│ Package of related modules, plugins, roles  │
│ Example: amazon.aws, community.general      │
│ Syntax: amazon.aws.ec2                      │
│ Downloaded separately from Galaxy           │
└──────────────────────────────────────────────┘

RELATIONSHIP:
Module is to Tool
Collection is to Toolbox
```

---

## Why Do We Need Collections?

### Problem 1: Code Organization

```
BEFORE COLLECTIONS:
Ansible repository structure chaos
├─ AWS modules (in core)
├─ Azure modules (separate)
├─ Docker modules (separate)
└─ Everything mixed together!

Maintaining nightmare:
- Hard to find what you need
- Difficult to update specific functionality
- Version conflicts
- Bloated core Ansible

AFTER COLLECTIONS:
Clean, organized structure
├─ amazon.aws/
├─ community.docker/
├─ community.kubernetes/
└─ Each maintains itself!

Benefits:
✓ Easy to find what you need
✓ Fast updates per collection
✓ No version conflicts
✓ Lean core Ansible
```

### Problem 2: Managing Different Ecosystems

```
PROBLEM:
AWS has 50+ services
Azure has 30+ services
Google Cloud has 20+ services
Kubernetes needs 10+ modules
Docker needs 5+ modules

Solution?
Collections! Each ecosystem can be:
- Maintained independently
- Updated separately
- Versioned differently
- Customized for their needs
```

### Problem 3: Community Contributions

```
BEFORE:
Community wants to add features to Ansible
│
└─ But it's in the core repository
   ├─ Long approval process
   ├─ Many requirements
   ├─ Slow releases
   └─ Frustration!

AFTER:
Community creates collections
│
└─ Their own repository
   ├─ Fast iteration
   ├─ Own release schedule
   ├─ Community governance
   └─ Everyone happy!

Result:
- Thousands of community-created modules
- Rapid innovation
- Flexible quality standards
```

### Problem 4: Minimal Core

```
Ansible Core Benefits:
├─ Smaller installation
├─ Faster updates
├─ Fewer dependencies
├─ Cleaner codebase
└─ Community-driven extensions

Collections Benefits:
├─ Use only what you need
├─ Install specific ecosystem
├─ No bloat
├─ Choose versions independently
└─ More flexibility!
```

---

## Collection Structure

### Anatomy of a Collection

```
amazon.aws/                           ← Collection directory
├── galaxy.yml                        ← Collection metadata
├── README.md                         ← Collection documentation
├── CHANGELOG.rst                     ← Release notes
├── LICENSE                           ← License
├── plugins/
│   ├── modules/                      ← Modules (actions)
│   │   ├── ec2.py
│   │   ├── s3.py
│   │   └── rds.py
│   ├── filter_plugins/               ← Filter plugins
│   │   └── aws_filters.py
│   ├── test_plugins/                 ← Test plugins
│   │   └── aws_tests.py
│   ├── lookup_plugins/               ← Lookup plugins
│   │   └── aws_lookups.py
│   └── inventory/                    ← Inventory plugins
│       └── aws_ec2.py
├── roles/                            ← Reusable roles
│   ├── ec2_instance/
│   │   ├── tasks/
│   │   ├── handlers/
│   │   ├── templates/
│   │   ├── files/
│   │   └── defaults/
│   └── s3_sync/
├── playbooks/                        ← Example playbooks
│   ├── example1.yml
│   └── example2.yml
├── docs/                             ← Extended documentation
│   ├── guide.md
│   └── examples.md
└── tests/                            ← Test files
    └── unit/
```

### Collection Naming

```
Collection names follow a pattern:
namespace.collection

Examples:
├─ amazon.aws          (AWS functionality)
├─ community.general   (General utilities)
├─ community.docker    (Docker functionality)
├─ community.kubernetes (Kubernetes)
├─ microsoft.azure     (Azure functionality)
└─ google.cloud        (Google Cloud functionality)

Namespace:
├─ company/cloud provider (amazon, microsoft, google)
├─ community (community-maintained)
└─ custom (your own collections)

Collection Name:
├─ Describes what it contains (aws, docker, kubernetes)
└─ lowercase, underscore-separated
```

### galaxy.yml - Collection Metadata

```yaml
# amazon.aws/galaxy.yml

namespace: amazon
name: aws
version: 1.0.0

authors:
  - Amazon

description: Ansible modules for AWS

license:
  - Apache-2.0

repository: https://github.com/ansible-collections/amazon.aws
documentation: https://docs.ansible.com/ansible/latest/collections/amazon/aws/

# Dependencies on other collections
dependencies:
  botocore: ">=1.12.3"

# Tags for searching
tags:
  - aws
  - cloud
  - ec2
  - rds
  - s3

# What this collection requires
requires_ansible: ">=2.9.10"
```

### Directory Structure Explained

```
plugins/                    ← All plugin types
├── modules/               ← DO things (tasks)
│   └── ec2.py            ├─ Install packages
│                         ├─ Start services
│                         └─ Manage files
├── filter_plugins/        ← TRANSFORM data
│   └── filters.py        ├─ Uppercase strings
│                         ├─ Split lists
│                         └─ Format JSON
├── test_plugins/          ← TEST conditions
│   └── tests.py          ├─ Is file?
│                         ├─ Is defined?
│                         └─ Matches pattern?
├── lookup_plugins/        ← GET external data
│   └── lookups.py        ├─ Read files
│                         ├─ Query APIs
│                         └─ Get env vars
└── inventory/             ← LOAD hosts from
    └── aws_ec2.py        ├─ AWS EC2 instances
                          ├─ Cloud provider
                          └─ Dynamic sources

roles/                      ← REUSABLE patterns
├── ec2_instance/          ├─ Common task sequences
├── s3_bucket/             ├─ Pre-configured behaviors
└── rds_database/          └─ Best practices

playbooks/                  ← EXAMPLES
├── example1.yml           ├─ How to use collection
├── example2.yml           ├─ Real-world scenarios
└── example3.yml           └─ Integration examples

docs/                       ← DOCUMENTATION
├── guide.md               ├─ User guides
├── examples.md            ├─ Code examples
└── reference.md           └─ API reference

tests/                      ← TESTING
├── unit/                  ├─ Unit tests
├── integration/           ├─ Integration tests
└── sanity/                └─ Sanity checks
```

---

## Finding and Installing Collections

### Finding Collections

#### Method 1: Ansible Galaxy Website

```
Visit: https://galaxy.ansible.com/

Features:
├─ Browse by category
├─ Search by keyword
├─ Filter by popularity
├─ Check ratings
├─ Read documentation
└─ See examples
```

#### Method 2: Command Line Search

```bash
# Search for collections
ansible-galaxy collection search docker

# Output shows:
# community.docker
# Example description: "Docker collection for Ansible"

# Search for specific functionality
ansible-galaxy collection search "kubernetes"

# More specific search
ansible-galaxy collection search --author community
```

#### Method 3: Check Available Collections

```bash
# List installed collections
ansible-galaxy collection list

# Output:
# Collection                 Version
# ----------------------- --------
# amazon.aws                  1.0.0
# community.docker            1.5.0
# community.general           2.0.0
# community.kubernetes        1.2.0
```

### Installing Collections

#### Method 1: Install Single Collection

```bash
# Install from Galaxy
ansible-galaxy collection install amazon.aws

# Install specific version
ansible-galaxy collection install amazon.aws:1.0.0

# Install from GitHub
ansible-galaxy collection install git+https://github.com/ansible-collections/amazon.aws.git

# Install from local tar file
ansible-galaxy collection install /path/to/collection.tar.gz
```

#### Method 2: Install from Requirements File

```yaml
# requirements.yml

collections:
  - name: amazon.aws
    version: 1.0.0
  
  - name: community.docker
    version: ">=1.5.0"
  
  - name: community.kubernetes
  
  - name: microsoft.azure
    version: 1.2.3

# Install all requirements
$ ansible-galaxy collection install -r requirements.yml
```

#### Method 3: Bulk Installation

```bash
# Install multiple collections
ansible-galaxy collection install amazon.aws community.docker community.kubernetes

# Install all in namespace
ansible-galaxy collection install community.*

# Install with upgrade
ansible-galaxy collection install --upgrade amazon.aws
```

### Where Collections Are Installed

```
Collections installed to:

Default location:
~/.ansible/collections/ansible_collections/
├── amazon/
│   └── aws/
│       ├── plugins/
│       ├── roles/
│       └── ...
├── community/
│   ├── docker/
│   ├── general/
│   └── kubernetes/
└── microsoft/
    └── azure/

Custom location (in ansible.cfg):
[defaults]
collections_paths = ~/my_collections:/etc/ansible/collections

Manual check:
$ ls ~/.ansible/collections/ansible_collections/
```

### Updating Collections

```bash
# Update single collection
ansible-galaxy collection install --upgrade amazon.aws

# Update all installed
ansible-galaxy collection install --upgrade --force

# Check for updates (dry run)
ansible-galaxy collection install -r requirements.yml --check
```

---

## Using Collections in Playbooks

### Fully Qualified Collection Names (FQCN)

```yaml
# Before collections: (didn't work for non-core)
- copy:
    src: file.txt
    dest: /tmp/file.txt

# With collections: Use FQCN (Fully Qualified Collection Name)
- ansible.builtin.copy:
    src: file.txt
    dest: /tmp/file.txt

# Pattern:
namespace.collection.module
├─ namespace: company or community
├─ collection: specific collection name
└─ module: the module to use

Examples:
├─ amazon.aws.ec2                    (AWS EC2 module)
├─ community.docker.docker           (Docker module)
├─ community.kubernetes.k8s          (Kubernetes module)
├─ microsoft.azure.azure_rm_instance (Azure VM)
└─ ansible.builtin.copy              (Core copy module)
```

### Method 1: Using FQCN (Recommended)

```yaml
---
- hosts: localhost
  tasks:
    # AWS collection - full name
    - name: Create EC2 instance
      amazon.aws.ec2:
        image_id: ami-12345678
        instance_type: t2.micro
        key_name: my_key

    # Docker collection - full name
    - name: Create Docker container
      community.docker.docker_container:
        name: my_container
        image: nginx

    # Kubernetes collection - full name
    - name: Create K8s pod
      community.kubernetes.k8s:
        name: my_pod
        api_version: v1
        kind: Pod

    # Core modules - still use FQCN
    - name: Copy file
      ansible.builtin.copy:
        src: file.txt
        dest: /tmp/

    - name: Install package
      ansible.builtin.apt:
        name: nginx
```

### Method 2: Using Collections with Collections Keyword

```yaml
---
- hosts: localhost
  collections:
    - amazon.aws
    - community.docker
  
  tasks:
    # No need for FQCN when declared above
    - name: Create EC2 instance
      ec2:
        image_id: ami-12345678

    # But still works with FQCN
    - name: Create container
      community.docker.docker_container:
        name: web
        image: nginx

# Advantages:
# ├─ Shorter task names
# ├─ Cleaner playbook
# └─ But less explicit
```

### Method 3: Using Roles from Collections

```yaml
---
- hosts: webservers
  
  pre_tasks:
    - name: Update package cache
      ansible.builtin.apt:
        update_cache: yes

  roles:
    # Role from collection
    - role: amazon.aws.ec2_instance
      vars:
        instance_type: t2.micro
        image_id: ami-12345678

    # Another role
    - role: community.docker.docker_setup
      vars:
        docker_version: latest

  post_tasks:
    - name: Verify setup
      ansible.builtin.debug:
        msg: "Setup complete"
```

### Real-World Example: AWS Deployment

```yaml
---
- hosts: localhost
  gather_facts: no
  collections:
    - amazon.aws
    - community.general
  
  vars:
    aws_region: us-east-1
    instance_count: 2
    instance_type: t2.micro

  tasks:
    # Create security group (AWS collection)
    - name: Create security group
      ec2_security_group:
        name: web_sg
        description: Security group for web servers
        region: "{{ aws_region }}"
        rules:
          - proto: tcp
            ports:
              - 80
              - 443
            cidr_ip: 0.0.0.0/0

    # Launch EC2 instances (AWS collection)
    - name: Launch instances
      ec2:
        image_id: ami-12345678
        instance_type: "{{ instance_type }}"
        count: "{{ instance_count }}"
        region: "{{ aws_region }}"
        security_group: web_sg
        tag_specifications:
          ResourceType: instance
          Tags:
            Name: WebServer
      register: instances

    # Wait for instances
    - name: Wait for instances to be running
      ec2_instance_info:
        instance_ids: "{{ instances.instance_ids }}"
        region: "{{ aws_region }}"
      until: instance.state.name == 'running'
      retries: 10
      delay: 5

    # Add to inventory dynamically (general collection)
    - name: Add instances to inventory
      add_host:
        name: "{{ item.public_ip_address }}"
        groups: web_servers
        ansible_user: ec2-user
      loop: "{{ instances.instances }}"

- hosts: web_servers
  become: yes
  collections:
    - ansible.builtin
    - community.general

  tasks:
    - name: Install web server
      yum:
        name: nginx
        state: present

    - name: Start nginx
      systemd:
        name: nginx
        state: started
        enabled: yes
```

---

## Popular Collections

### Cloud Platform Collections

#### amazon.aws

```yaml
# Provides AWS functionality
- amazon.aws.ec2                  # EC2 instances
- amazon.aws.s3                   # S3 buckets
- amazon.aws.rds                  # RDS databases
- amazon.aws.iam                  # Identity and Access
- amazon.aws.vpc                  # Virtual networks
- amazon.aws.elb                  # Load balancers

# Install:
ansible-galaxy collection install amazon.aws

# Usage:
- amazon.aws.ec2:
    image_id: ami-12345678
    instance_type: t2.micro
```

#### microsoft.azure

```yaml
# Provides Azure functionality
- microsoft.azure.azure_rm_instance           # VMs
- microsoft.azure.azure_rm_storage_account    # Storage
- microsoft.azure.azure_rm_database_server    # Databases
- microsoft.azure.azure_rm_network_interface  # Networking

# Install:
ansible-galaxy collection install microsoft.azure

# Usage:
- microsoft.azure.azure_rm_instance:
    resource_group: mygroup
    name: myvm
```

#### google.cloud

```yaml
# Provides Google Cloud functionality
- google.cloud.gcp_compute_instance           # Compute Engine
- google.cloud.gcp_sql_instance               # Cloud SQL
- google.cloud.gcp_storage_bucket             # Cloud Storage

# Install:
ansible-galaxy collection install google.cloud

# Usage:
- google.cloud.gcp_compute_instance:
    name: myvm
    zone: us-central1-a
```

### Container & Orchestration Collections

#### community.docker

```yaml
# Provides Docker functionality
- community.docker.docker_container           # Containers
- community.docker.docker_image                # Images
- community.docker.docker_network              # Networks
- community.docker.docker_volume               # Volumes
- community.docker.docker_compose              # Docker Compose

# Install:
ansible-galaxy collection install community.docker

# Usage:
- community.docker.docker_container:
    name: web
    image: nginx
    ports:
      - "80:80"
```

#### community.kubernetes

```yaml
# Provides Kubernetes functionality
- community.kubernetes.k8s                    # Kubernetes resources
- community.kubernetes.helm                   # Helm charts
- community.kubernetes.kubectl                # Kubectl operations

# Install:
ansible-galaxy collection install community.kubernetes

# Usage:
- community.kubernetes.k8s:
    state: present
    definition:
      apiVersion: v1
      kind: Pod
      metadata:
        name: my-pod
```

### General Utilities Collection

#### community.general

```yaml
# Provides general utilities
- community.general.slack            # Slack notifications
- community.general.mail             # Email
- community.general.github_webhook   # GitHub webhooks
- community.general.mysql_db         # MySQL databases
- community.general.postgresql_db    # PostgreSQL
- community.general.redis            # Redis

# Install:
ansible-galaxy collection install community.general

# Usage:
- community.general.slack:
    token: "{{ slack_token }}"
    msg: "Deployment complete"
    channel: "#deployments"
```

### Network Equipment Collections

#### cisco.ios

```yaml
# Provides Cisco IOS functionality
- cisco.ios.ios_command              # Run commands
- cisco.ios.ios_config               # Configure devices
- cisco.ios.ios_interface            # Configure interfaces

# Install:
ansible-galaxy collection install cisco.ios
```

#### arista.eos

```yaml
# Provides Arista EOS functionality
- arista.eos.eos_command
- arista.eos.eos_config
- arista.eos.eos_interface

# Install:
ansible-galaxy collection install arista.eos
```

### Finding More Collections

```bash
# Search Galaxy
ansible-galaxy collection search --author community

# Browse online
# https://galaxy.ansible.com/

# Check GitHub
# https://github.com/ansible-collections/

# See Ansible docs
# https://docs.ansible.com/ansible/latest/collections/
```

---

## Collection Best Practices

### Best Practice 1: Use FQCN (Always!)

```yaml
# ❌ NOT RECOMMENDED
- copy:
    src: file
    dest: /tmp/file

# ✅ RECOMMENDED
- ansible.builtin.copy:
    src: file
    dest: /tmp/file

# ✅ ALSO GOOD
- name: Copy file
  ansible.builtin.copy:
    src: file
    dest: /tmp/file
```

### Best Practice 2: Explicit Collections Declaration

```yaml
# ❌ Less clear
- hosts: servers
  tasks:
    - ec2:
        # Which collection is this from?

# ✅ Clear and explicit
- hosts: servers
  collections:
    - amazon.aws
  tasks:
    - ec2:
        # Obviously from amazon.aws
```

### Best Practice 3: Pin Collection Versions

```yaml
# ❌ Bad: breaks when collection updates
---
- name: Deploy
  amazon.aws.ec2:
    # Future version might break this!

# ✅ Good: consistent, predictable
---
- name: Deploy
  amazon.aws.ec2:
    # Version pinned in requirements.yml

# requirements.yml
collections:
  - name: amazon.aws
    version: ">=1.0.0,<2.0.0"
    # Ensures compatibility
```

### Best Practice 4: Document Collection Dependencies

```yaml
# playbook.yml
---
# Requirements:
# - amazon.aws collection
# - boto3 Python package
# - AWS credentials configured
#
# Usage:
#   ansible-galaxy collection install -r requirements.yml
#   ansible-playbook playbook.yml

- hosts: localhost
  collections:
    - amazon.aws
  
  tasks:
    - name: Create instance
      amazon.aws.ec2:
        # ...
```

### Best Practice 5: Use Requirements Files

```yaml
# requirements.yml

---
collections:
  # Production versions
  - name: amazon.aws
    version: "1.5.0"
  
  - name: community.docker
    version: "1.10.0"
  
  - name: community.general
    version: "2.5.0"
  
  # Development versions
  - name: community.kubernetes
    version: ">=2.0.0"

# Install:
ansible-galaxy collection install -r requirements.yml

# Benefits:
# ├─ Version control
# ├─ Team consistency
# ├─ CI/CD integration
# └─ Easy updates
```

### Best Practice 6: Check Collection Documentation

```bash
# View collection info
ansible-doc -l -t module -k amazon.aws

# View module documentation
ansible-doc amazon.aws.ec2

# View available modules in collection
ansible-doc -l -t module | grep amazon

# Get help
ansible-doc amazon.aws.ec2 -v
```

---

## Creating Custom Collections

### Directory Structure

```
my_organization.my_collection/
├── galaxy.yml              ← Metadata
├── README.md               ← Documentation
├── LICENSE                 ← License
├── CHANGELOG.rst           ← Change log
├── plugins/
│   ├── modules/            ← Custom modules
│   │   └── custom_module.py
│   ├── filter_plugins/     ← Custom filters
│   │   └── custom_filters.py
│   └── lookup_plugins/     ← Custom lookups
│       └── custom_lookup.py
├── roles/                  ← Reusable roles
│   └── custom_role/
├── playbooks/              ← Example playbooks
│   └── example.yml
├── docs/                   ← Documentation
│   └── guide.md
└── tests/                  ← Tests
    └── sanity_checks.yml
```

### Create galaxy.yml

```yaml
# my_organization/my_collection/galaxy.yml

namespace: my_organization
name: my_collection
version: 1.0.0

authors:
  - My Name <my.email@example.com>

description: >-
  My custom collection for managing infrastructure

license:
  - MIT

repository: https://github.com/myorg/my_collection
documentation: https://github.com/myorg/my_collection/docs

tags:
  - infrastructure
  - custom
  - utilities

requires_ansible: ">=2.9.10"

# Dependencies on other collections
dependencies:
  "amazon.aws": ">=1.0.0"
  "community.general": ">=1.0.0"
```

### Create Custom Module

```python
# plugins/modules/custom_task.py

from ansible.module_utils.basic import AnsibleModule

def main():
    module = AnsibleModule(
        argument_spec=dict(
            name=dict(type='str', required=True),
            value=dict(type='str', required=True),
            state=dict(choices=['present', 'absent'], default='present'),
        ),
        supports_check_mode=True
    )

    name = module.params['name']
    value = module.params['value']
    state = module.params['state']

    # Module logic here
    result = {
        'changed': True,
        'name': name,
        'value': value,
        'state': state,
    }

    module.exit_json(**result)

if __name__ == '__main__':
    main()
```

### Create Custom Role

```yaml
# roles/custom_role/tasks/main.yml
---
- name: Configure application
  debug:
    msg: "Configuring {{ app_name }}"

- name: Create directories
  file:
    path: "{{ item }}"
    state: directory
  loop:
    - "/etc/{{ app_name }}"
    - "/var/lib/{{ app_name }}"
    - "/var/log/{{ app_name }}"

- name: Deploy configuration
  template:
    src: config.j2
    dest: "/etc/{{ app_name }}/config.yml"
    owner: "{{ app_user }}"
    group: "{{ app_group }}"
```

### Build and Publish

```bash
# Build collection
ansible-galaxy collection build

# Output: my_organization-my_collection-1.0.0.tar.gz

# Test locally
ansible-galaxy collection install ./my_organization-my_collection-1.0.0.tar.gz

# Publish to Galaxy
ansible-galaxy collection publish ./my_organization-my_collection-1.0.0.tar.gz --api-key YOUR_KEY

# Publish to GitHub
git push origin main
```

---

## Troubleshooting Collections

### Problem 1: Collection Not Found

```bash
# Error: "Collection not found"

# Solution 1: Install collection
ansible-galaxy collection install amazon.aws

# Solution 2: Check installed collections
ansible-galaxy collection list

# Solution 3: Check collection path
export ANSIBLE_COLLECTIONS_PATHS=~/.ansible/collections

# Solution 4: Update ANSIBLE_LIBRARY
ansible-playbook playbook.yml -e ansible_library=~/.ansible/collections/

# Solution 5: Check syntax
ansible-playbook --syntax-check playbook.yml
```

### Problem 2: Wrong Module Name

```bash
# Error: "module not found in collection"

# ❌ Wrong
- amazon.aws_ec2:  # Wrong!
    # This is incorrect syntax

# ✅ Correct
- amazon.aws.ec2:  # Correct!
    # namespace.collection.module

# ❌ Wrong
- ec2:  # Not found!
    # Forgot collection name

# ✅ Correct
- amazon.aws.ec2:  # Found!
    # Full path needed
```

### Problem 3: Collection Version Conflict

```bash
# Error: "Collection version not compatible"

# Solution 1: Check installed version
ansible-galaxy collection list amazon.aws

# Solution 2: Upgrade collection
ansible-galaxy collection install --upgrade amazon.aws

# Solution 3: Install specific version
ansible-galaxy collection install amazon.aws:1.0.0

# Solution 4: Update requirements.yml
# Change version constraint to compatible range
collections:
  - name: amazon.aws
    version: ">=1.0.0,<2.0.0"

# Solution 5: Reinstall
ansible-galaxy collection install --force amazon.aws
```

### Problem 4: Missing Dependencies

```bash
# Error: "Dependency not found"

# Solution 1: Check requirements
cat requirements.yml
# Look for missing dependencies

# Solution 2: Install dependencies
pip install boto3  # Python package
pip install botocore

# Solution 3: Install collection dependencies
ansible-galaxy collection install amazon.aws

# Automatically installs declared dependencies
```

### Problem 5: Documentation Issues

```bash
# Cannot find documentation

# Solution 1: Check available modules
ansible-doc -l -t module | grep amazon

# Solution 2: View module documentation
ansible-doc amazon.aws.ec2

# Solution 3: Check online docs
# https://docs.ansible.com/ansible/latest/collections/amazon/aws/

# Solution 4: Collection documentation
cd ~/.ansible/collections/ansible_collections/amazon/aws/
cat README.md
```

### Debugging Collections

```bash
# Enable verbose output
ansible-playbook playbook.yml -v

# Very verbose
ansible-playbook playbook.yml -vv

# Debug mode
ansible-playbook playbook.yml -vvv

# Check collection syntax
ansible-playbook --syntax-check playbook.yml

# Dry run
ansible-playbook --check playbook.yml

# See collection location
ansible-doc -l -t module amazon.aws | head

# Import test
python3 -c "from ansible.collections.ansible_collections.amazon.aws import *"
```

---

## Collections Command Reference

```bash
# SEARCH
ansible-galaxy collection search docker
ansible-galaxy collection search --author community

# INSTALL
ansible-galaxy collection install amazon.aws
ansible-galaxy collection install amazon.aws:1.0.0
ansible-galaxy collection install -r requirements.yml

# LIST
ansible-galaxy collection list
ansible-galaxy collection list amazon.aws

# UPDATE
ansible-galaxy collection install --upgrade amazon.aws
ansible-galaxy collection install --upgrade -r requirements.yml

# REMOVE
ansible-galaxy collection delete amazon.aws

# BUILD (custom collections)
ansible-galaxy collection build

# PUBLISH (custom collections)
ansible-galaxy collection publish collection.tar.gz --api-key KEY

# DOCUMENTATION
ansible-doc -l -t module -k amazon
ansible-doc amazon.aws.ec2
ansible-doc -l -t plugin | grep amazon
```

---

## Summary: Collections Quick Reference

### What Are Collections?

```
Collections = Packages of Ansible content
├─ Modules (tasks)
├─ Plugins (filters, tests, lookups, callbacks)
├─ Roles (reusable patterns)
├─ Documentation
└─ Examples
```

### Why Collections?

```
Benefits:
├─ Organization (one collection = one ecosystem)
├─ Maintainability (manage independently)
├─ Community contributions (easy to add)
├─ Minimal core (only what you need)
└─ Flexibility (choose versions)
```

### How to Use?

```
1. Find collection
   ansible-galaxy collection search <name>

2. Install collection
   ansible-galaxy collection install <namespace.name>

3. Use in playbook
   - <namespace.name>.<plugin_type>.<name>:

4. Check documentation
   ansible-doc <namespace.name>.<name>
```

### Popular Collections

```
Cloud:
├─ amazon.aws          (AWS)
├─ microsoft.azure     (Azure)
├─ google.cloud        (Google Cloud)

Containers:
├─ community.docker    (Docker)
├─ community.kubernetes (Kubernetes)

General:
├─ community.general   (Utilities)
└─ ansible.builtin     (Core)
```

---

## Key Takeaways

### You Now Know

✅ What collections are  
✅ Why we use collections  
✅ How to find collections  
✅ How to install collections  
✅ How to use collections in playbooks  
✅ Popular collections to use  
✅ Best practices  
✅ How to create custom collections  
✅ How to troubleshoot issues  

### What's Next

1. Install amazon.aws collection
2. Use it in a playbook
3. Explore community.general
4. Create custom modules
5. Build your own collection

---

## Glossary

| Term | Meaning |
|------|---------|
| Collection | Package of Ansible content |
| Namespace | Organization/company name |
| FQCN | Fully Qualified Collection Name |
| Module | Task action |
| Plugin | Enhancement/tool |
| Role | Reusable pattern |
| Galaxy | Repository for collections |
| Requirements | Dependencies file |
| Metadata | Information about collection |

---

## Conclusion

Collections are central to modern Ansible. They organize code, enable community contributions, and allow flexible ecosystem management. Start with popular collections like amazon.aws or community.docker, then explore creating your own as you get comfortable.

**Happy collecting! 🚀**
