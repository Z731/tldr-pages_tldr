# scoop

## English introduction

> A command-line installer for Windows.
> More information: <https://scoop.sh>.

## 中文介绍

> Windows 的命令行安装程序。
> 更多信息：<https://scoop.sh>.

## Command examples

- EN: Install a package:

`scoop install {{package}}`

- 中文：安装一个包：

`scoop install {{包名}}`

- EN: Remove a package:

`scoop uninstall {{package}}`

- 中文：删除一个包：

`scoop uninstall {{包名}}`

- EN: Update all installed packages:

`scoop update --all`

- 中文：更新所有已安装的包：

`scoop update *`

- EN: List installed packages:

`scoop list`

- 中文：列出所有已安装的包：

`scoop list`

- EN: Display information about a package:

`scoop info {{package}}`

- 中文：显示一个包的信息：

`scoop info {{包名}}`

- EN: Search for a package:

`scoop search {{package}}`

- 中文：搜索一个包：

`scoop search {{包名}}`

- EN (no matching Chinese example): Remove old versions of all packages and clear the download cache:

`scoop cleanup --cache --all`

- 中文（无匹配英文示例）：移除所有包的旧版本并清理下载缓存：

`scoop cleanup -k *`
