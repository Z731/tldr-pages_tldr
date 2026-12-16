# yaourt

## English introduction

> Arch Linux utility for building packages from the Arch User Repository.
> More information: <https://linuxcommandlibrary.com/man/yaourt>.

## 中文介绍

> Arch Linux 中用于从 Arch User Repository 中构建软件包的工具。
> 更多信息：<https://linuxcommandlibrary.com/man/yaourt>.

## Command examples

- EN: Synchronize and update all packages (including AUR):

`yaourt -Syua`

- 中文：同步并更新所有软件包（包括 AUR）：

`yaourt -Syua`

- EN: Install a new package (includes AUR):

`yaourt -S {{package_name}}`

- 中文：安装一个新的软件包（包括 AUR）：

`yaourt -S {{软件包}}`

- EN: Remove a package and its dependencies (includes AUR packages):

`yaourt -Rs {{package_name}}`

- 中文：移除一个软件包和它的依赖（包括 AUR 软件包）：

`yaourt -Rs {{软件包}}`

- EN: Search the package database for a keyword (including AUR):

`yaourt -Ss {{package_name}}`

- 中文：在软件包数据库中搜索一个关键字（包括 AUR）：

`yaourt -Ss {{软件包}}`

- EN: List installed packages, versions, and repositories (AUR packages will be listed under the repository name 'local'):

`yaourt -Q`

- 中文：列出已安装的软件包、版本和仓库（AUR 软件包将被列在 'local' 仓库下）：

`yaourt -Q`
