# bower

## English introduction

> A package manager optimized for front-end web development.
> A package can be a GitHub user/repo shorthand, a Git endpoint, a URL or a registered package.
> More information: <https://bower.io/>.

## 中文介绍

> 前端 web 开发的包管理优化工具。
> 一个包可以是 GitHub 中 user/repo 的缩写，一个 Git 端口，一个 URL 链接或者一个已注册的包。
> 更多信息：<https://bower.io/>.

## Command examples

- EN: Install a project's dependencies, listed in its bower.json:

`bower install`

- 中文：安装列在项目下 的 `bower.json` 文件中的依赖：

`bower install`

- EN: Install one or more packages to the bower_components directory:

`bower install {{package}} {{package}}`

- 中文：安装一个或者多个依赖到 `bower_components` 目录：

`bower install {{包名1}} {{包名2}}`

- EN: Uninstall packages locally from the bower_components directory:

`bower uninstall {{package}} {{package}}`

- 中文：从本地的 `bower_components` 目录卸载依赖：

`bower uninstall {{包名1}} {{包名2}}`

- EN: List local packages and possible updates:

`bower list`

- 中文：列出本地包和可能的更新项：

`bower list`

- EN: Display help information about a bower command:

`bower help {{command}}`

- 中文：显示 bower 指令的帮助信息：

`bower help {{指令}}`

- EN: Create a `bower.json` file for your package:

`bower init`

- 中文：创建你的项目的 `bower.json`：

`bower init`

- EN: Install a specific dependency version, and add it to `bower.json`:

`bower install {{local_name}}={{package}}#{{version}} --save`

- 中文：安装时候指定依赖的版本号，并添加到 `bower.json`：

`bower install {{local_name}}={{package}}#{{version}} --save`
