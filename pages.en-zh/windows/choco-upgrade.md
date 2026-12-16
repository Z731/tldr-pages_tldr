# choco upgrade

## English introduction

> Upgrade one or more packages with Chocolatey.
> More information: <https://chocolatey.org/docs/commands-upgrade>.

## 中文介绍

> 使用 Chocolatey 升级一个或多个包。
> 更多信息：<https://chocolatey.org/docs/commands-upgrade>.

## Command examples

- EN: Upgrade one or more space-separated packages:

`choco upgrade {{package(s)}}`

- 中文：升级一个或多个用空格分隔的软件包：

`choco upgrade {{包名 包名 ..}}`

- EN: Upgrade to a specific version of a package:

`choco upgrade {{package}} --version {{version}}`

- 中文：将一个包升级到指定版本：

`choco upgrade {{包名}} --version {{版本号}}`

- EN: Upgrade all packages:

`choco upgrade all`

- 中文：升级全部包：

`choco upgrade all`

- EN: Upgrade all except specified comma-separated packages:

`choco upgrade all --except "{{package(s)}}"`

- 中文：升级除指定的用逗号分隔的包之外的所有包：

`choco upgrade all --except "{{包名 , 包名 ..}}"`

- EN: Confirm all prompts automatically:

`choco upgrade {{package}} --yes`

- 中文：自动确认所有提示：

`choco upgrade {{包名}} --yes`

- EN: Specify a custom source to receive packages from:

`choco upgrade {{package}} --source {{source_url|alias}}`

- 中文：从自定义源处升级包：

`choco upgrade {{包名}} --source {{源 URL|别名}}`

- EN: Provide a username and password for authentication:

`choco upgrade {{package}} --user {{username}} --password {{password}}`

- 中文：提供一个用户名和密码来进行验证：

`choco upgrade {{包}} --user {{用户名}} --password {{密码}}`
