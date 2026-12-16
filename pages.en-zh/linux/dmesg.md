# dmesg

## English

> Write the kernel messages to standard output.
> More information: <https://manned.org/dmesg>.

- Show kernel messages:

`dmesg`

- Show kernel error messages:

`dmesg --level err`

- Show kernel messages and keep reading new ones, similar to `tail -f` (available in kernels 3.5.0 and newer):

`dmesg -w`

- Show how much physical memory is available on this system:

`dmesg | grep -i memory`

- Show kernel messages 1 page at a time:

`dmesg | less`

- Show kernel messages with a timestamp (available in kernels 3.5.0 and newer):

`dmesg -T`

- Show kernel messages in human-readable form (available in kernels 3.5.0 and newer):

`dmesg -H`

- Colorize output (available in kernels 3.5.0 and newer):

`dmesg -L`

## 中文

> 显示或控制内核环形缓冲区。
> 更多信息：<https://manned.org/dmesg>.

- 显示来自内核环形缓冲区的所有消息：

`dmesg`

- 只显示严重错误级别的消息：

`dmesg --level err`

- 等待新消息。仅在具有可读性的系统上支持此功能，类似于 `tail -f`（从内核 3.5.0 版本开始）：

`dmesg -w`

- 显示此系统上有多少物理内存可用：

`dmesg | grep -i memory`

- 以分页方式显示内核缓冲区的所有消息：

`dmesg | less`

- 打印人类可读的时间戳（从内核 3.5.0 版本开始）：

`dmesg -T`

- 启用人类可读的输出：

`dmesg -H`

- 着色输出：

`dmesg -L`
