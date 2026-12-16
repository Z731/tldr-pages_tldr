# a2dissite

## English introduction

> Disable an Apache virtual host on Debian-based OSes.
> More information: <https://manpages.debian.org/latest/apache2/a2dissite.8.en.html>.

## 中文介绍

> 在基于 Debian 的操作系统上禁用 Apache 虚拟主机。
> 更多信息：<https://manpages.debian.org/latest/apache2/a2dissite.8.en.html>.

## Command examples

- EN: Disable a virtual host:

`sudo a2dissite {{virtual_host}}`

- 中文：禁用虚拟主机：

`sudo a2dissite {{虚拟主机名}}`

- EN: Don't show informative messages:

`sudo a2dissite --quiet {{virtual_host}}`

- 中文：不显示信息性消息：

`sudo a2dissite --quiet {{虚拟主机名}}`
