# rhel_day2_ops

An Ansible role template for Day 2 operations on Red Hat Enterprise Linux systems.

This template is intended to be adapted for operational maintenance tasks such as:

- package baseline enforcement
- service state management
- sysctl and limits tuning
- log rotation and journald controls
- optional patching workflow
- health checks and post-change validation

## Role structure

- `defaults/`: safe default variables
- `vars/`: OS-specific mappings
- `tasks/`: task entrypoints grouped by operation type
- `handlers/`: service reload/restart actions
- `templates/`: example managed configuration templates
- `files/`: static managed files
- `meta/`: Galaxy metadata and dependency placeholder

## Example playbook

```yaml
- name: Day 2 operations for RHEL
  hosts: rhel
  become: true
  roles:
    - role: rhel_day2_ops
```

## Key variables

Common variables are defined in `defaults/main.yml`. Typical overrides:

```yaml
rhel_day2_ops_packages_present:
  - vim-enhanced
  - rsync

rhel_day2_ops_packages_absent:
  - telnet

rhel_day2_ops_services:
  - name: chronyd
    enabled: true
    state: started
  - name: firewalld
    enabled: true
    state: started

rhel_day2_ops_sysctl:
  vm.swappiness: "10"
  net.ipv4.ip_forward: "0"

rhel_day2_ops_limits:
  - domain: "*"
    type: soft
    item: nofile
    value: 65535
  - domain: "*"
    type: hard
    item: nofile
    value: 65535
```

## Notes

- The role defaults to non-disruptive behavior.
- Package updates are disabled by default and must be explicitly enabled.
- Reboot is never forced by default.
- Health checks are basic placeholders and should be extended for your environment.
