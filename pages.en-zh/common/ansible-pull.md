# ansible-pull

## English introduction

> Pull ansible playbooks from a VCS repo and executes them for the local host.
> More information: <https://docs.ansible.com/ansible/latest/cli/ansible-pull.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Pull a playbook from a VCS and execute a default local.yml playbook:

`ansible-pull -U {{repository_url}}`

- EN (no matching Chinese example): Pull a playbook from a VCS and execute a specific playbook:

`ansible-pull -U {{repository_url}} {{playbook}}`

- EN (no matching Chinese example): Pull a playbook from a VCS at a specific branch and execute a specific playbook:

`ansible-pull -U {{repository_url}} -C {{branch}} {{playbook}}`

- EN (no matching Chinese example): Pull a playbook from a VCS, specify hosts file and execute a specific playbook:

`ansible-pull -U {{repository_url}} -i {{hosts_file}} {{playbook}}`
