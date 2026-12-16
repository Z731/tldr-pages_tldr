# choco list

## English introduction

> Display a list of packages with Chocolatey.
> More information: <https://chocolatey.org/docs/commands-list>.

## 中文介绍

> 使用 Chocolatey 显示包列表。
> 更多信息：<https://chocolatey.org/docs/commands-list>.

## Command examples

- EN: Display all available packages:

`choco list`

- 中文：列出所有可用的包：

`choco list`

- EN: Display all locally installed packages:

`choco list --local-only`

- 中文：列出所有本地已安装的包：

`choco list --local-only`

- EN: Display a list including local programs:

`choco list --include-programs`

- 中文：显示包含本地程序的列表：

`choco list --include-programs`

- EN: Display only approved packages:

`choco list --approved-only`

- 中文：只显示已批准的包：

`choco list --approved-only`

- EN: Specify a custom source to display packages from:

`choco list --source {{source_url|alias}}`

- 中文：Specify a custom source to display packages from 指定一个源来显示包列表：

`choco list --source {{源 URL|别名}}`

- EN: Provide a username and password for authentication:

`choco list --user {{username}} --password {{password}}`

- 中文：提供一个用户名和密码来进行验证：

`choco list --user {{用户名}} --password {{密码}}`
