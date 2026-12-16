# apt-mark

## English introduction

> Utility to change the status of installed packages.
> More information: <https://manpages.debian.org/latest/apt/apt-mark.8.html>.

## 中文介绍

> 修改已安装软件包状态的工具。
> 更多信息：<https://manpages.debian.org/latest/apt/apt-mark.8.html>.

## Command examples

- EN: Mark a package as automatically installed:

`sudo apt-mark auto {{package_name}}`

- 中文：将一个软件包标记为自动安装：

`sudo apt-mark auto {{软件包名}}`

- EN: Hold a package at its current version and prevent updates to it:

`sudo apt-mark hold {{package_name}}`

- 中文：将一个软件包保持在当前版本，防止对其更新：

`sudo apt-mark hold {{软件包名}}`

- EN: Allow a package to be updated again:

`sudo apt-mark unhold {{package_name}}`

- 中文：允许对一个软件包更新：

`sudo apt-mark unhold {{软件包名}}`

- EN: Show manually installed packages:

`apt-mark showmanual`

- 中文：列出手动安装的软件包：

`apt-mark showmanual`

- EN: Show held packages that aren't being updated:

`apt-mark showhold`

- 中文：列出保持当前版本而不更新的软件包：

`apt-mark showhold`
