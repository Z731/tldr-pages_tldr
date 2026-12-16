# apt-get

## English introduction

> Debian and Ubuntu package management utility.
> Search for packages using `apt-cache`.
> More information: <https://manpages.debian.org/latest/apt/apt-get.8.html>.

## 中文介绍

> Debian 和 Ubuntu 的软件包管理工具。
> 使用 `apt-cache` 查找包。
> 更多信息：<https://manpages.debian.org/latest/apt/apt-get.8.html>.

## Command examples

- EN: Update the list of available packages and versions (it's recommended to run this before other `apt-get` commands):

`apt-get update`

- 中文：更新可用软件包及其版本列表（推荐在其他 `apt-get` 命令运行之前使用）：

`apt-get update`

- EN: Install a package, or update it to the latest available version:

`apt-get install {{package}}`

- 中文：安装一个软件包或更新到最新版本：

`apt-get install {{软件包}}`

- EN: Remove a package:

`apt-get remove {{package}}`

- 中文：移除一个软件包：

`apt-get remove {{软件包}}`

- EN: Remove a package and its configuration files:

`apt-get purge {{package}}`

- 中文：移除一个软件包及其配置文件：

`apt-get purge {{软件包}}`

- EN: Upgrade all installed packages to their newest available versions:

`apt-get upgrade`

- 中文：升级所有已安装软件包到最新版本：

`apt-get upgrade`

- EN: Clean the local repository - removing package files (`.deb`) from interrupted downloads that can no longer be downloaded:

`apt-get autoclean`

- 中文：清理本地仓库 - 移除下载中断后无法再继续下载的（`.deb`）包文件：

`apt-get autoclean`

- EN: Remove all packages that are no longer needed:

`apt-get autoremove`

- 中文：移除所有不再需要的软件包：

`apt-get autoremove`

- EN: Upgrade installed packages (like `upgrade`), but remove obsolete packages and install additional packages to meet new dependencies:

`apt-get dist-upgrade`

- 中文：升级已安装的软件包（类似于 `upgrade`），移除过时的软件包并安装额外的软件包以满足新的依赖：

`apt-get dist-upgrade`
