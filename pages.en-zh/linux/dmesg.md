# dmesg

## English introduction

> Write the kernel messages to standard output.
> More information: <https://manned.org/dmesg>.

## 中文介绍

> 显示或控制内核环形缓冲区。
> 更多信息：<https://manned.org/dmesg>.

## Command examples

- EN: Show kernel messages:

`dmesg`

- 中文：显示来自内核环形缓冲区的所有消息：

`dmesg`

- EN: Show kernel error messages:

`dmesg --level err`

- 中文：只显示严重错误级别的消息：

`dmesg --level err`

- EN: Show kernel messages and keep reading new ones, similar to `tail -f` (available in kernels 3.5.0 and newer):

`dmesg -w`

- 中文：等待新消息。仅在具有可读性的系统上支持此功能，类似于 `tail -f`（从内核 3.5.0 版本开始）：

`dmesg -w`

- EN: Show how much physical memory is available on this system:

`dmesg | grep -i memory`

- 中文：显示此系统上有多少物理内存可用：

`dmesg | grep -i memory`

- EN: Show kernel messages 1 page at a time:

`dmesg | less`

- 中文：以分页方式显示内核缓冲区的所有消息：

`dmesg | less`

- EN: Show kernel messages with a timestamp (available in kernels 3.5.0 and newer):

`dmesg -T`

- 中文：打印人类可读的时间戳（从内核 3.5.0 版本开始）：

`dmesg -T`

- EN: Show kernel messages in human-readable form (available in kernels 3.5.0 and newer):

`dmesg -H`

- 中文：启用人类可读的输出：

`dmesg -H`

- EN: Colorize output (available in kernels 3.5.0 and newer):

`dmesg -L`

- 中文：着色输出：

`dmesg -L`
