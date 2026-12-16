# aurman

## English

> An Arch Linux utility to build and install packages from the Arch User Repository.
> See also `pacman`.
> More information: <https://github.com/polygamma/aurman>.

- Synchronize and update all packages:

`aurman --sync --refresh --sysupgrade`

- Synchronize and update all packages without show changes of `PKGBUILD` files:

`aurman --sync --refresh --sysupgrade --noedit`

- Install a new package:

`aurman --sync {{package_name}}`

- Install a new package without show changes of `PKGBUILD` files:

`aurman --sync --noedit {{package_name}}`

- Install a new package without prompting:

`aurman --sync --noedit --noconfirm {{package_name}}`

- Search the package database for a keyword from the official repositories and AUR:

`aurman --sync --search {{keyword}}`

- Remove a package and its dependencies:

`aurman --remove --recursive --nosave {{package_name}}`

- Clear the package cache (use two `--clean` flags to clean all packages):

`aurman --sync --clean`

## 中文

> 用来构建和安装 AUR 包的 Arch Linux 实用工具。
> 参见 `pacman`.
> 更多信息：<https://github.com/polygamma/aurman>.

- 同步并更新所有包：

`aurman --sync --refresh --sysupgrade`

- 同步并更新所有包但不显示 `PKGBUILD` 文件的变动：

`aurman --sync --refresh --sysupgrade --noedit`

- 安装一个新包：

`aurman --sync {{包名}}`

- 安装一个新包但不显示 `PKGBUILD` 文件的变动：

`aurman --sync --noedit {{包名}}`

- 无确认提示安装一个新包：

`aurman --sync --noedit --noconfirm {{包名}}`

- 在官方仓库和 AUR 的包数据库中查找关键字：

`aurman --sync --search {{关键字}}`

- 移除一个包及其依赖：

`aurman --remove --recursive --nosave {{包名}}`

- 清除包缓存（用两次 `--clean` 参数清除所有包缓存）：

`aurman --sync --clean`
