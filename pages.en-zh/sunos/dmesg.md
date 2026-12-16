# dmesg

## English introduction

> Write the kernel messages to standard output.
> More information: <https://www.unix.com/man-page/sunos/1m/dmesg>.

## 中文介绍

> 将内核消息写入标准输出。
> 更多信息：<https://www.unix.com/man-page/sunos/1m/dmesg>.

## Command examples

- EN: Show kernel messages:

`dmesg`

- 中文：显示内核消息：

`dmesg`

- EN: Show how much physical memory is available on this system:

`dmesg | grep -i memory`

- 中文：显示此系统上可用的物理内存：

`dmesg | grep -i memory`

- EN: Show kernel messages 1 page at a time:

`dmesg | less`

- 中文：一次显示一页内核消息：

`dmesg | less`
