# apt

## English introduction

> Package management utility for Debian based distributions.
> Recommended replacement for `apt-get` when used interactively in Ubuntu versions 16.04 and later.
> For equivalent commands in other package managers, see <https://wiki.archlinux.org/title/Pacman/Rosetta>.
> More information: <https://manpages.debian.org/latest/apt/apt.8.html>.

## 中文介绍

> 基于 Debian 的发行版上的软件包管理工具。
> 在 Ubuntu 16.04 及之后版本推荐用它代替 `apt-get` 。
> 更多信息：<https://manpages.debian.org/latest/apt/apt.8.html>.

## Command examples

- EN: Update the list of available packages and versions (it's recommended to run this before other `apt` commands):

`sudo apt update`

- 中文：更新可用软件包及其版本列表（推荐在运行其他 apt 命令前首先运行该命令）：

`sudo apt update`

- EN: Search for a given package:

`apt search {{package}}`

- 中文：查找指定软件包：

`apt search {{软件包}}`

- EN: Show information for a package:

`apt show {{package}}`

- 中文：显示关于指定软件包的信息：

`apt show {{软件包}}`

- EN: Install a package, or update it to the latest available version:

`sudo apt install {{package}}`

- 中文：安装指定软件包或将指定软件包更新到最新版本：

`sudo apt install {{软件包}}`

- EN: Remove a package (using `purge` instead also removes its configuration files):

`sudo apt remove {{package}}`

- 中文：移除指定软件包（使用 `purge` 同时移除其配置文件）：

`sudo apt remove {{软件包}}`

- EN: Upgrade all installed packages to their newest available versions:

`sudo apt upgrade`

- 中文：将所有已安装软件包更新到最新可用版本：

`sudo apt upgrade`

- EN: List all packages:

`apt list`

- 中文：列出所有软件包：

`apt list`

- EN: List installed packages:

`apt list --installed`

- 中文：列出已安装的软件包：

`apt list --installed`
