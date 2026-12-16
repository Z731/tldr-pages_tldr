# zypper

## English introduction

> SUSE & openSUSE package management utility.
> For equivalent commands in other package managers, see <https://wiki.archlinux.org/title/Pacman/Rosetta>.
> More information: <https://en.opensuse.org/SDB:Zypper_manual>.

## 中文介绍

> SUSE & openSUSE 的软件包管理工具。
> 更多信息：<https://en.opensuse.org/SDB:Zypper_manual>.

## Command examples

- EN: Synchronize list of packages and versions available:

`zypper refresh`

- 中文：同步可用的软件包和版本列表：

`zypper refresh`

- EN: Install a new package:

`zypper install {{package}}`

- 中文：安装一个新的软件包：

`zypper install {{软件包}}`

- EN: Remove a package:

`zypper remove {{package}}`

- 中文：移除一个软件包：

`zypper remove {{软件包}}`

- EN: Upgrade installed packages to the newest available versions:

`zypper update`

- 中文：将已安装的软件包升级到最新的可用版本：

`zypper update`

- EN: Search package via keyword:

`zypper search {{keyword}}`

- 中文：通过关键字搜索软件包：

`zypper search {{关键字}}`

- EN (no matching Chinese example): Show information related to configured repositories:

`zypper repos --sort-by-priority`
