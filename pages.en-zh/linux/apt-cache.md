# apt-cache

## English introduction

> Debian and Ubuntu package query tool.
> More information: <https://manpages.debian.org/latest/apt/apt-cache.8.html>.

## 中文介绍

> Debian 和 Ubuntu 的包查询工具。
> 更多信息：<https://manpages.debian.org/latest/apt/apt-cache.8.html>.

## Command examples

- EN: Search for a package in your current sources:

`apt-cache search {{query}}`

- 中文：在当前的软件源中查找一个软件包：

`apt-cache search {{软件包}}`

- EN: Show information about a package:

`apt-cache show {{package}}`

- 中文：显示指定软件包的相关信息：

`apt-cache show {{软件包}}`

- EN: Show whether a package is installed and up to date:

`apt-cache policy {{package}}`

- 中文：查看一个软件包是否安装或是否为最新：

`apt-cache policy {{软件包}}`

- EN: Show dependencies for a package:

`apt-cache depends {{package}}`

- 中文：显示一个软件包的依赖项：

`apt-cache depends {{软件包}}`

- EN: Show packages that depend on a particular package:

`apt-cache rdepends {{package}}`

- 中文：列出依赖指定软件包的所有软件包：

`apt-cache rdepends {{软件包}}`
