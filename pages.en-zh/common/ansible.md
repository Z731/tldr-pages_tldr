# ansible

## English introduction

> Manage groups of computers remotely over SSH. (use the `/etc/ansible/hosts` file to add new groups/hosts).
> Some subcommands such as `ansible galaxy` have their own usage documentation.
> More information: <https://www.ansible.com/>.

## 中文介绍

> 通过 SSH 协议远程管理计算机组。使用 `/etc/ansible/hosts` 文件来添加组 / 主机。
> 此命令也有关于其子命令的文件，例如：`ansible galaxy`.
> 更多信息：<https://www.ansible.com/>.

## Command examples

- EN: List hosts belonging to a group:

`ansible {{group}} --list-hosts`

- 中文：列出给定组下的所有主机：

`ansible {{组}} --list-hosts`

- EN: Ping a group of hosts by invoking the ping module:

`ansible {{group}} -m ping`

- 中文：调用 ping 模块来 ping 一组主机：

`ansible {{组}} -m ping`

- EN: Display facts about a group of hosts by invoking the setup module:

`ansible {{group}} -m setup`

- 中文：通过调用安装模块来显示关于一组主机的信息：

`ansible {{组}} -m setup`

- EN: Execute a command on a group of hosts by invoking command module with arguments:

`ansible {{group}} -m command -a '{{my_command}}'`

- 中文：调用命令模块并使用给定的参数来对一组主机执行命令：

`ansible {{组}} -m command -a '{{命令}}'`

- EN: Execute a command with administrative privileges:

`ansible {{group}} --become --ask-become-pass -m command -a '{{my_command}}'`

- 中文：以管理员权限执行一个命令：

`ansible {{组}} --become --ask-become-pass -m command -a '{{命令}}'`

- EN: Execute a command using a custom inventory file:

`ansible {{group}} -i {{inventory_file}} -m command -a '{{my_command}}'`

- 中文：使用自定义的清单文件执行一个命令：

`ansible {{组}} -i {{清单文件}} -m command -a '{{命令}}'`

- EN (no matching Chinese example): List the groups in an inventory:

`ansible localhost -m debug -a '{{var=groups.keys()}}'`
