# choco info

## English introduction

> Display detailed information about a package with Chocolatey.
> More information: <https://chocolatey.org/docs/commands-info>.

## 中文介绍

> 显示有关 Chocolatey 包的详细信息。
> 更多信息：<https://chocolatey.org/docs/commands-info>.

## Command examples

- EN: Display information on a specific package:

`choco info {{package}}`

- 中文：显示指定包的信息：

`choco info {{包名}}`

- EN: Display information for a local package only:

`choco info {{package}} --local-only`

- 中文：显示一个本地已安装包的信息：

`choco info {{包名}} --local-only`

- EN: Specify a custom source to receive packages information from:

`choco info {{package}} --source {{source_url|alias}}`

- 中文：从一个自定义的源来获取包的信息：

`choco info {{包名}} --source {{源 URL|别名}}`

- EN: Provide a username and password for authentication:

`choco info {{package}} --user {{username}} --password {{password}}`

- 中文：提供一个用户名和密码来进行验证：

`choco info {{包名}} --user {{用户名}} --password {{密码}}`
