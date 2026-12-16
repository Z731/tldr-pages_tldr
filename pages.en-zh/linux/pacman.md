# pacman

## English introduction

> Arch Linux package manager utility.
> Some subcommands such as `pacman sync` have their own usage documentation.
> For equivalent commands in other package managers, see <https://wiki.archlinux.org/title/Pacman/Rosetta>.
> More information: <https://man.archlinux.org/man/pacman.8>.

## 中文介绍

> Arch Linux 的软件包管理器工具。
> 更多信息：<https://man.archlinux.org/man/pacman.8>.

## Command examples

- EN: Synchronize and update all packages:

`sudo pacman -Syu`

- 中文：同步并更新所有软件包：

`sudo pacman -Syu`

- EN: Install a new package:

`sudo pacman -S {{package_name}}`

- 中文：安装一个新的软件包：

`sudo pacman -S {{软件包}}`

- EN: Remove a package and its dependencies:

`sudo pacman -Rs {{package_name}}`

- 中文：删除一个软件包及其依赖：

`sudo pacman -Rs {{软件包}}`

- EN: Search the package database for a regular expression or keyword:

`pacman -Ss "{{search_pattern}}"`

- 中文：在软件包数据库中搜索正则表达式或关键字：

`pacman -Ss "{{软件包}}"`

- EN: List installed packages and versions:

`pacman -Q`

- 中文：列出已安装的软件包和版本：

`pacman -Q`

- EN: List only the explicitly installed packages and versions:

`pacman -Qe`

- 中文：仅列出明确安装的软件包和版本：

`pacman -Qe`

- EN (no matching Chinese example): List orphan packages (installed as dependencies but not actually required by any package):

`pacman -Qtdq`

- 中文（无匹配英文示例）：查找哪个包拥有某个文件：

`pacman -Qo {{文件名}}`

- EN: Empty the entire pacman cache:

`sudo pacman -Scc`

- 中文：清空软件包缓存以释放空间：

`sudo pacman -Scc`
