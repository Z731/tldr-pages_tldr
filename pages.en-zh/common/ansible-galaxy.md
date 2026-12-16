# ansible-galaxy

## English introduction

> Create and manage Ansible roles.
> More information: <https://docs.ansible.com/ansible/latest/cli/ansible-galaxy.html>.

## 中文介绍

> 创建和管理 Ansible 角色。
> 更多信息：<https://docs.ansible.com/ansible/latest/cli/ansible-galaxy.html>.

## Command examples

- EN: Install a role:

`ansible-galaxy install {{username}}.{{role_name}}`

- 中文：安装一个角色：

`ansible-galaxy install {{用户名.角色名}}`

- EN: Remove a role:

`ansible-galaxy remove {{username}}.{{role_name}}`

- 中文：移除一个角色：

`ansible-galaxy remove {{用户名.角色名}}`

- EN: List installed roles:

`ansible-galaxy list`

- 中文：列出已安装的角色：

`ansible-galaxy list`

- EN: Search for a given role:

`ansible-galaxy search {{role_name}}`

- 中文：搜索一个指定的角色：

`ansible-galaxy search {{角色名}}`

- EN: Create a new role:

`ansible-galaxy init {{role_name}}`

- 中文：创建一个新的角色：

`ansible-galaxy init {{角色名}}`

- EN (no matching Chinese example): Get information about a user role:

`ansible-galaxy role info {{username}}.{{role_name}}`

- EN (no matching Chinese example): Get information about a collection:

`ansible-galaxy collection info {{username}}.{{collection_name}}`
