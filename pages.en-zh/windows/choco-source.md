# choco source

## English introduction

> Manage sources for packages with Chocolatey.
> More information: <https://chocolatey.org/docs/commands-source>.

## 中文介绍

> 使用 Chocolatey 管理包的源。
> 更多信息：<https://chocolatey.org/docs/commands-source>.

## Command examples

- EN: List currently available sources:

`choco source list`

- 中文：列出当前可用的源：

`choco source list`

- EN: Add a new package source:

`choco source add --name {{name}} --source {{url}}`

- 中文：添加一个新的包源：

`choco source add --name {{名称}} --source {{url}}`

- EN: Add a new package source with credentials:

`choco source add --name {{name}} --source {{url}} --user {{username}} --password {{password}}`

- 中文：添加包含凭据的新包源：

`choco source add --name {{名称}} --source {{url}} --user {{用户名}} --password {{密码}}`

- EN: Add a new package source with a client certificate:

`choco source add --name {{name}} --source {{url}} --cert {{path/to/certificate}}`

- 中文：使用客户端证书添加新的包源：

`choco source add --name {{名称}} --source {{url}} --cert {{证书的路径}}`

- EN: Enable a package source:

`choco source enable --name {{name}}`

- 中文：启用一个包源：

`choco source enable --name {{名称}}`

- EN: Disable a package source:

`choco source disable --name {{name}}`

- 中文：禁用一个包源：

`choco source disable --name {{名称}}`

- EN: Remove a package source:

`choco source remove --name {{name}}`

- 中文：移除一个包源：

`choco source remove --name {{名称}}`
