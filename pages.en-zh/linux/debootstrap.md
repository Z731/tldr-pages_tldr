# debootstrap

## English introduction

> Create a basic Debian system.
> More information: <https://wiki.debian.org/Debootstrap>.

## 中文介绍

> 创建一个基本的 `Debian` 系统。
> 更多信息：<https://wiki.debian.org/Debootstrap>.

## Command examples

- EN: Create a Debian stable release system inside the `debian-root` directory:

`sudo debootstrap stable {{path/to/debian-root/}} https://deb.debian.org/debian`

- 中文：在 `debian-root` 目录中创建一个 `Debian` 稳定分支系统：

`sudo debootstrap stable {{path/to/debian-root/}} https://deb.debian.org/debian`

- EN (no matching Chinese example): Create a minimal system including only required packages:

`sudo debootstrap --variant=minbase stable {{path/to/debian-root/}}`

- EN: Create an Ubuntu 20.04 system inside the `focal-root` directory with a local mirror:

`sudo debootstrap focal {{path/to/focal-root/}} {{file:///path/to/mirror/}}`

- 中文：使用本地镜像在 `focal-root` 目录中创建一个 `Ubuntu 20.04` 系统：

`sudo debootstrap focal {{path/to/focal-root/}} {{file:///path/to/mirror/}}`

- EN: Switch to a bootstrapped system:

`sudo chroot {{path/to/root}}`

- 中文：切换到可引导系统：

`sudo chroot {{path/to/root}}`

- EN: List available releases:

`ls /usr/share/debootstrap/scripts/`

- 中文：列出可用的版本：

`ls /usr/share/debootstrap/scripts/`
