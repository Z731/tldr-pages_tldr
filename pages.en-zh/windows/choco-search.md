# choco search

## English

> Search for a local or remote package with Chocolatey.
> More information: <https://chocolatey.org/docs/commands-search>.

- Search for a package:

`choco search {{query}}`

- Search for a package locally:

`choco search {{query}} --local-only`

- Only include exact matches in the results:

`choco search {{query}} --exact`

- Confirm all prompts automatically:

`choco search {{query}} --yes`

- Specify a custom source to search for packages in:

`choco search {{query}} --source {{source_url|alias}}`

- Provide a username and password for authentication:

`choco search {{query}} --user {{username}} --password {{password}}`

## 中文

> 使用 Chocolatey 搜索一个本地或远程的包。
> 更多信息：<https://chocolatey.org/docs/commands-search>.

- 搜索一个包：

`choco search {{查询语句}}`

- 搜索一个本地的包：

`choco search {{查询语句}} --local-only`

- 只显示包含完全匹配的结果：

`choco search {{查询语句}} --exact`

- 自动确认所有提示：

`choco search {{查询语句}} --yes`

- 从自定义的源处搜索包：

`choco search {{查询语句}} --source {{源 URL|别名}}`

- 提供一个用户名和密码来进行验证：

`choco search {{查询语句}} --user {{用户名}} --password {{密码}}`
