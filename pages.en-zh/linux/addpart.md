# addpart

## English introduction

> Tells the Linux kernel about the existence of the specified partition.
> The command is a simple wrapper around the `add partition` ioctl.
> More information: <https://manned.org/addpart>.

## 中文介绍

> 将特定分区的存在告知 Linux 内核。
> 这个命令是 `add partition` ioctl 的简单封装。
> 更多信息：<https://manned.org/addpart>.

## Command examples

- EN: Tell the kernel about the existence of the specified partition:

`addpart {{device}} {{partition}} {{start}} {{length}}`

- 中文：将特定分区的存在告知 Linux 内核：

`addpart {{设备名}} {{分区名}} {{起始点}} {{长度}}`
