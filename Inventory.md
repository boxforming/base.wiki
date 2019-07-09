---
---

## Working with ansible inventory

It's recommended to dive into [official guide](https://docs.ansible.com/ansible/latest/user_guide/intro_inventory.html), but to getting started you can follow steps below,
and then read the docs.

After bootstrapping you'll have control machine with require software
and at least one target machine with remote access.

Ansible provide two modes of operation - run one module or run playbook.

To describe which machines should be affected by ansible command, you'll need to supply inventory file.

Sample inventory:

```ini
[demo]
10.1.104.35 workDir=c:\work controlPort=50350
;10.0.1.12 workDir=c:\work

[facade]
10.1.114.15 workDir=c:\work controlPort=50150

[windows:children]
demo
facade

[windows:vars]
pwd="{{ lookup('env','PWD') }}"
ansible_connection=winrm
ansible_winrm_cert_pem="{{ pwd }}/.ansible/director_cert.pem"
ansible_winrm_cert_key_pem="{{ pwd }}/.ansible/director_cert_key.pem"
ansible_winrm_transport=certificate
ansible_winrm_server_cert_validation=ignore
```

In this inventory you can see 3 groups: `demo`, `facade` and `windows`.
`windows` group used to be a parent for other two and thus provide common variables `ansible_*`.

Additionally every host in group have it's own `workDir` and `controlPort` variable.

Target machine's certificates located at `.ansible` directory.

Put sample inventory into `.ansible/inventory.ini` and modify to your needs.

Let's test access to the all machines in the demo group. Command below will launch
ansible with setup module (`-m setup`).

```
ansible -i ./.ansible/inventory.ini demo -m setup
```

More complicated task: playbook with single task (`.ansible/reload-multimon.yml`).

```yaml
---
- hosts: "{{ host }}"
  tasks:
    - name: Refreshing MultiMon
      win_uri:
        url: "http://localhost:{{ controlPort }}/api/control/refresh"
        method: GET
        force_basic_auth: yes
        user: aaa
        password: bbb
      register: http_output
```

We provide targets (`hosts` key) through `host` variable at command launch. 

In this case command will be like this:

```
ansible-playbook -e host=demo -i ./.ansible/inventory.ini ./.ansible/reload-multimon.yml
```