# bower

## English

> A package manager optimized for front-end web development.
> A package can be a GitHub user/repo shorthand, a Git endpoint, a URL or a registered package.
> More information: <https://bower.io/>.

- Install a project's dependencies, listed in its bower.json:

`bower install`

- Install one or more packages to the bower_components directory:

`bower install {{package}} {{package}}`

- Uninstall packages locally from the bower_components directory:

`bower uninstall {{package}} {{package}}`

- List local packages and possible updates:

`bower list`

- Display help information about a bower command:

`bower help {{command}}`

- Create a `bower.json` file for your package:

`bower init`

- Install a specific dependency version, and add it to `bower.json`:

`bower install {{local_name}}={{package}}#{{version}} --save`

## 中文

> 前端 web 开发的包管理优化工具。
> 一个包可以是 GitHub 中 user/repo 的缩写，一个 Git 端口，一个 URL 链接或者一个已注册的包。
> 更多信息：<https://bower.io/>.

- 安装列在项目下 的 `bower.json` 文件中的依赖：

`bower install`

- 安装一个或者多个依赖到 `bower_components` 目录：

`bower install {{包名1}} {{包名2}}`

- 从本地的 `bower_components` 目录卸载依赖：

`bower uninstall {{包名1}} {{包名2}}`

- 列出本地包和可能的更新项：

`bower list`

- 显示 bower 指令的帮助信息：

`bower help {{指令}}`

- 创建你的项目的 `bower.json`：

`bower init`

- 安装时候指定依赖的版本号，并添加到 `bower.json`：

`bower install {{local_name}}={{package}}#{{version}} --save`
