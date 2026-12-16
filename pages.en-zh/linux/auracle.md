# auracle

## English introduction

> Command-line tool used to interact with Arch Linux's User Repository, commonly referred to as the AUR.
> More information: <https://github.com/falconindy/auracle>.

## 中文介绍

> 用来和 Arch Linux 用户仓库交互的命令行工具，这个仓库通常被称作 AUR.
> 更多信息：<https://github.com/falconindy/auracle>.

## Command examples

- EN: Display AUR packages that match a regular expression:

`auracle search '{{regular_expression}}'`

- 中文：显示符合一个正则表达式的 AUR 包：

`auracle search '{{regular_expression}}'`

- EN: Display package information for a space-separated list of AUR packages:

`auracle info {{package1}} {{package2}}`

- 中文：显示 AUR 包列表的包信息，包名以一个单独的空格分隔：

`auracle info {{package1}} {{package2}}`

- EN: Display the `PKGBUILD` file (build information) for a space-separated list of AUR packages:

`auracle show {{package1}} {{package2}}`

- 中文：显示 AUR 包列表的 `PKGBUILD` 文件（编译信息），包名以一个单独的空格分隔：

`auracle show {{package1}} {{package2}}`

- EN: Display updates for installed AUR packages:

`auracle outdated`

- 中文：显示已安装 AUR 包的更新：

`auracle outdated`
