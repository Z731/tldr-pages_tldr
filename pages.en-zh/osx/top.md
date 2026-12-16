# top

## English introduction

> Display dynamic real-time information about running processes.
> More information: <https://ss64.com/osx/top.html>.

## 中文介绍

> 显示运行进程的动态实时信息。
> 更多信息：<https://ss64.com/osx/top.html>.

## Command examples

- EN: Start top, all options are available in the interface:

`top`

- 中文：执行 top 命令，界面中提供所有选项：

`top`

- EN: Start top sorting processes by internal memory size (default order - process ID):

`top -o mem`

- 中文：按内部内存大小排序进程（默认顺序 - 进程 ID）：

`top -o mem`

- EN: Start top sorting processes first by CPU, then by running time:

`top -o cpu -O time`

- 中文：首先按 CPU 启动顺序排序进程，然后按运行时间排序：

`top -o cpu -O time`

- EN: Start top displaying only processes owned by given user:

`top -user {{user_name}}`

- 中文：只显示给定用户拥有的进程：

`top -user {{用户名}}`

- EN: Get help about interactive commands:

`?`

- 中文：获取有关交互式命令的帮助（我测试并没看到这个功能）：

`?`
