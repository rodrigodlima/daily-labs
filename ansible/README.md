# Ansible notes

Short, practical notes collected while studying and testing.

## Run ad-hoc ping

```bash
ansible all -i inventory.ini -m ping
```

## Check mode with diff

```bash
ansible-playbook site.yml --check --diff
```

## List hosts matched by a pattern

```bash
ansible webservers --list-hosts
```

## Encrypt a single string

```bash
ansible-vault encrypt_string 's3cr3t' --name 'db_password'
```

## Limit run to one host

```bash
ansible-playbook site.yml --limit web01
```

## Gather facts for one host

```bash
ansible web01 -m setup -a 'filter=ansible_distribution*'
```

## Handlers

```yaml
handlers:
  - name: restart nginx
    ansible.builtin.service:
      name: nginx
      state: restarted
```

## Loop with dict

```yaml
- ansible.builtin.user:
    name: "{{ item.name }}"
    groups: "{{ item.groups }}"
  loop: "{{ users }}"
```

## Run tasks by tag

```bash
ansible-playbook site.yml --tags nginx
```

## Lint playbooks

```bash
ansible-lint playbooks/
```

## Create a role skeleton

```bash
ansible-galaxy role init roles/webserver
```

## Template module

```yaml
- ansible.builtin.template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: restart nginx
```

## Conditionals

```yaml
- ansible.builtin.apt:
    name: nginx
  when: ansible_os_family == 'Debian'
```

## Install collections

```bash
ansible-galaxy collection install -r requirements.yml
```

## Debug a variable

```yaml
- ansible.builtin.debug:
    var: hostvars[inventory_hostname]
```

## Run with more verbosity

```bash
ansible-playbook site.yml -vvv
```

## Set facts at runtime

```yaml
- ansible.builtin.set_fact:
    app_url: "https://{{ inventory_hostname }}"
```

## Serial rolling updates

```yaml
- hosts: web
  serial: 2
```

## Blocks with rescue

```yaml
- block:
    - ansible.builtin.command: /opt/deploy.sh
  rescue:
    - ansible.builtin.debug:
        msg: deploy failed, rolling back
```
