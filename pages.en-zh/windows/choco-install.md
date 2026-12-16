# choco install

## English

> Install one or more packages with Chocolatey.
> More information: <https://chocolatey.org/docs/commands-install>.

- Install one or more space-separated packages:

`choco install {{package(s)}}`

- Install packages from a custom configuration file:

`choco install {{path/to/packages.config}}`

- Install a specific nuspec or nupkg file:

`choco install {{path/to/file}}`

- Install a specific version of a package:

`choco install {{package}} --version {{version}}`

- Allow installing multiple versions of a package:

`choco install {{package}} --allow-multiple`

- Confirm all prompts automatically:

`choco install {{package}} --yes`

- Specify a custom source to receive packages from:

`choco install {{package}} --source {{source_url|alias}}`

- Provide a username and password for authentication:

`choco install {{package}} --user {{username}} --password {{password}}`

## 中文

> 使用 Chocolatey 下载一个或多个包。
> 更多信息：<https://chocolatey.org/docs/commands-install>.

- 安装一个或多个用空格分隔的软件包：

`choco install {{包名 包名 ..}}`

- 从一个自定义的配置文件中安装包：

`choco install {{配置文件的路径}}`

- 安装一个特定的 "nuspec" 或 "nupkg" 文件：

`choco install {{文件的路径}}`

- 安装一个指定版本的包：

`choco install {{包名}} --version {{版本号}}`

- 允许安装一个包的多个版本：

`choco install {{包名}} --allow-multiple`

- 自动确认所有提示：

`choco install {{包名}} --yes`

- 从自定义的源处获取包：

`choco install {{包名}} --source {{源 URL|别名}}`

- 提供一个用户名和密码来进行验证：

`choco install {{包名}} --user {{用户名}} --password {{密码}}`
