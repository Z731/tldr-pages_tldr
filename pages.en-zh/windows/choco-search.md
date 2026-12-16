# choco search

## English introduction

> Search for a local or remote package with Chocolatey.
> More information: <https://chocolatey.org/docs/commands-search>.

## 中文介绍

> 使用 Chocolatey 搜索一个本地或远程的包。
> 更多信息：<https://chocolatey.org/docs/commands-search>.

## Command examples

- EN: Search for a package:

`choco search {{query}}`

- 中文：搜索一个包：

`choco search {{查询语句}}`

- EN: Search for a package locally:

`choco search {{query}} --local-only`

- 中文：搜索一个本地的包：

`choco search {{查询语句}} --local-only`

- EN: Only include exact matches in the results:

`choco search {{query}} --exact`

- 中文：只显示包含完全匹配的结果：

`choco search {{查询语句}} --exact`

- EN: Confirm all prompts automatically:

`choco search {{query}} --yes`

- 中文：自动确认所有提示：

`choco search {{查询语句}} --yes`

- EN: Specify a custom source to search for packages in:

`choco search {{query}} --source {{source_url|alias}}`

- 中文：从自定义的源处搜索包：

`choco search {{查询语句}} --source {{源 URL|别名}}`

- EN: Provide a username and password for authentication:

`choco search {{query}} --user {{username}} --password {{password}}`

- 中文：提供一个用户名和密码来进行验证：

`choco search {{查询语句}} --user {{用户名}} --password {{密码}}`
