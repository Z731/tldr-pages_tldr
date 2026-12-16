# choco outdated

## English introduction

> Check for outdated packages with Chocolatey.
> More information: <https://chocolatey.org/docs/commands-outdated>.

## 中文介绍

> 使用 Chocolatey 检查过时的包。
> 更多信息：<https://chocolatey.org/docs/commands-outdated>.

## Command examples

- EN: Display a list of outdated packages in table format:

`choco outdated`

- 中文：用表格的形式列出过时的包：

`choco outdated`

- EN: Ignore pinned packages in the output:

`choco outdated --ignore-pinned`

- 中文：忽略输出中的固定包：

`choco outdated --ignore-pinned`

- EN: Specify a custom source to check packages from:

`choco outdated --source {{source_url|alias}}`

- 中文：从自定义的源处检查过时的包：

`choco outdated --source {{源 URL|别名}}`

- EN: Provide a username and password for authentication:

`choco outdated --user {{username}} --password {{password}}`

- 中文：提供一个用户名和密码来进行验证：

`choco outdated --user {{用户名}} --password {{密码}}`
