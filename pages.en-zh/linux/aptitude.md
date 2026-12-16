# aptitude

## English introduction

> Debian and Ubuntu package management utility.
> More information: <https://manpages.debian.org/latest/aptitude/aptitude.8.html>.

## 中文介绍

> Debian 和 Ubuntu 上的软件包管理工具。
> 更多信息：<https://manpages.debian.org/latest/aptitude/aptitude.8.html>.

## Command examples

- EN: Synchronize list of packages and versions available. This should be run first, before running subsequent aptitude commands:

`aptitude update`

- 中文：同步可用软件包及其版本列表，在运行后续 aptitude 命令前，应该首先运行该命令：

`aptitude update`

- EN: Install a new package and its dependencies:

`aptitude install {{package}}`

- 中文：安装一个新的软件包及其依赖：

`aptitude install {{软件包}}`

- EN: Search for a package:

`aptitude search {{package}}`

- 中文：查找一个软件包：

`aptitude search {{软件包}}`

- EN: Search for an installed package (`?installed` is an aptitude search term):

`aptitude search '?installed({{package}})'`

- 中文：查找一个已安装的软件包（`?installed` 是一个 aptitude 搜索项）：

`aptitude search '?installed({{软件包}})'`

- EN: Remove a package and all packages depending on it:

`aptitude remove {{package}}`

- 中文：移除一个软件包并移除所有依赖它的软件包：

`aptitude remove {{软件包}}`

- EN: Upgrade installed packages to the newest available versions:

`aptitude upgrade`

- 中文：更新已安装软件包到最新版本：

`aptitude upgrade`

- EN: Upgrade installed packages (like `aptitude upgrade`) including removing obsolete packages and installing additional packages to meet new package dependencies:

`aptitude full-upgrade`

- 中文：更新已安装的软件包（类似于 `aptitude upgrade` 命令），移除过时的软件包并安装额外的软件包以满足新的软件包依赖项：

`aptitude full-upgrade`

- EN: Put an installed package on hold to prevent it from being automatically upgraded:

`aptitude hold '?installed({{package}})'`

- 中文：锁定一个已安装的软件包以便阻止它自动升级：

`aptitude hold '?installed({{软件包}})'`
