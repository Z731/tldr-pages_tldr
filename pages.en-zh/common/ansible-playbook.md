# ansible-playbook

## English introduction

> Execute tasks defined in playbook on remote machines over SSH.
> More information: <https://docs.ansible.com/ansible/latest/cli/ansible-playbook.html>.

## 中文介绍

> 通过 SSH 协议在远程计算机上执行 playbook 中定义的任务。
> 更多信息：<https://docs.ansible.com/ansible/latest/cli/ansible-playbook.html>.

## Command examples

- EN: Run tasks in playbook:

`ansible-playbook {{playbook}}`

- 中文：执行 playbook 中的任务：

`ansible-playbook {{playbook}}`

- EN: Run tasks in playbook with custom host inventory:

`ansible-playbook {{playbook}} -i {{inventory_file}}`

- 中文：在给定的主机清单文件中执行 playbook 中的命令：

`ansible-playbook {{playbook}} -i {{清单文件}}`

- EN: Run tasks in playbook with extra variables defined via the command-line:

`ansible-playbook {{playbook}} -e "{{variable1}}={{value1}} {{variable2}}={{value2}}"`

- 中文：通过定义在命令行中额外的变量执行 playbook 中的任务：

`ansible-playbook {{playbook}} -e "{{变量 1}}={{值 1}} {{变量 2}}={{值 2}}"`

- EN: Run tasks in playbook with extra variables defined in a JSON file:

`ansible-playbook {{playbook}} -e "@{{variables.json}}"`

- 中文：通过定义在一个 json 格式的文件中额外的变量执行 playbook 中的任务：

`ansible-playbook {{playbook}} -e "@{{variables.json}}"`

- EN (no matching Chinese example): Run tasks in playbook for the given tags:

`ansible-playbook {{playbook}} --tags {{tag1,tag2}}`

- EN (no matching Chinese example): Run tasks in a playbook starting at a specific task:

`ansible-playbook {{playbook}} --start-at {{task_name}}`
