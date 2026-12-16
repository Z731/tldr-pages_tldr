# a2query

## English introduction

> Retrieve runtime configuration from Apache on Debian-based OSes.
> More information: <https://manpages.debian.org/latest/apache2/a2query.html>.

## 中文介绍

> 在基于 Debian 的操作系统上查看 Apache 运行配置。
> 更多信息：<https://manpages.debian.org/latest/apache2/a2query.html>.

## Command examples

- EN: List enabled Apache modules:

`sudo a2query -m`

- 中文：列出启用的 Apache 模块：

`sudo a2query -m`

- EN: Check if a specific module is installed:

`sudo a2query -m {{module_name}}`

- 中文：查看某个模块是否已安装：

`sudo a2query -m {{模块名}}`

- EN: List enabled virtual hosts:

`sudo a2query -s`

- 中文：列出已启用的虚拟主机：

`sudo a2query -s`

- EN: Display the currently enabled Multi Processing Module:

`sudo a2query -M`

- 中文：显示已启用的多进程模块：

`sudo a2query -M`

- EN: Display the Apache version:

`sudo a2query -v`

- 中文：显示 Apache 版本：

`sudo a2query -v`
