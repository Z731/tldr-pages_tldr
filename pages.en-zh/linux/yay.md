# yay

## English

> Yet Another Yogurt: A utility for Arch Linux to build and install packages from the Arch User Repository.
> Also see `pacman`.
> More information: <https://github.com/Jguer/yay>.

- Interactively search and install packages from the repos and AUR:

`yay {{package_name|search_term}}`

- Synchronize and update all packages from the repos and AUR:

`yay`

- Synchronize and update only AUR packages:

`yay -Sua`

- Install a new package from the repos and AUR:

`yay -S {{package_name}}`

- Remove an installed package and both its dependencies and configuration files:

`yay -Rns {{package_name}}`

- Search the package database for a keyword from the repos and AUR:

`yay -Ss {{keyword}}`

- Remove orphaned packages (installed as dependencies but not required by any package):

`yay -Yc`

- Show statistics for installed packages and system health:

`yay -Ps`

## 中文

> Yet Another Yogurt: 一个用于 Arch Linux 的工具，用于从 Arch User Repository 中构建和安装软件包。
> 另见 `pacman`。
> 更多信息：<https://github.com/Jguer/yay>.

- 从仓库和 AUR 中交互式搜索和安装软件包：

`yay {{软件包|搜索词}}`

- 同步并更新所有来自仓库和 AUR 的软件包：

`yay`

- 只同步和更新 AUR 软件包：

`yay -Sua`

- 从仓库和 AUR 中安装一个新的软件包：

`yay -S {{软件包}}`

- 从仓库和 AUR 中搜索软件包数据库中的关键词：

`yay -Ss {{关键词}}`

- 显示已安装软件包和系统健康状况的统计数据：

`yay -Ps`
