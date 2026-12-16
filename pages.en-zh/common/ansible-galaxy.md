# ansible-galaxy

## English

> Create and manage Ansible roles.
> More information: <https://docs.ansible.com/ansible/latest/cli/ansible-galaxy.html>.

- Install a role:

`ansible-galaxy install {{username}}.{{role_name}}`

- Remove a role:

`ansible-galaxy remove {{username}}.{{role_name}}`

- List installed roles:

`ansible-galaxy list`

- Search for a given role:

`ansible-galaxy search {{role_name}}`

- Create a new role:

`ansible-galaxy init {{role_name}}`

- Get information about a user role:

`ansible-galaxy role info {{username}}.{{role_name}}`

- Get information about a collection:

`ansible-galaxy collection info {{username}}.{{collection_name}}`

## 中文

> 创建和管理 Ansible 角色。
> 更多信息：<https://docs.ansible.com/ansible/latest/cli/ansible-galaxy.html>.

- 安装一个角色：

`ansible-galaxy install {{用户名.角色名}}`

- 移除一个角色：

`ansible-galaxy remove {{用户名.角色名}}`

- 列出已安装的角色：

`ansible-galaxy list`

- 搜索一个指定的角色：

`ansible-galaxy search {{角色名}}`

- 创建一个新的角色：

`ansible-galaxy init {{角色名}}`
