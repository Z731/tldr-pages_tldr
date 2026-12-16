# adduser

## English introduction

> User addition utility.
> More information: <https://manpages.debian.org/latest/adduser/adduser.html>.

## 中文介绍

> 添加用户的工具。
> 更多信息：<https://manpages.debian.org/latest/adduser/adduser.html>.

## Command examples

- EN: Create a new user with a default home directory and prompt the user to set a password:

`adduser {{username}}`

- 中文：创建一个新用户，在默认路径创建 home 目录，并提示用户设置密码：

`adduser {{用户名}}`

- EN: Create a new user without a home directory:

`adduser --no-create-home {{username}}`

- 中文：创建一个新用户，不生成 home 目录：

`adduser --no-create-home {{用户名}}`

- EN: Create a new user with a home directory at the specified path:

`adduser --home {{path/to/home}} {{username}}`

- 中文：创建一个新用户，并在指定路径下创建 home 目录：

`adduser --home {{home 路径}} {{用户名}}`

- EN: Create a new user with the specified shell set as the login shell:

`adduser --shell {{path/to/shell}} {{username}}`

- 中文：创建一个新用户，并指定登录 shell：

`adduser --shell {{shell 路径}} {{用户名}}`

- EN: Create a new user belonging to the specified group:

`adduser --ingroup {{group}} {{username}}`

- 中文：创建一个新用户，并指定其用户组：

`adduser --ingroup {{用户组}} {{用户名}}`
