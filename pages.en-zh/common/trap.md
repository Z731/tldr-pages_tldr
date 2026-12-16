# trap

## English introduction

> Automatically execute commands after receiving signals by processes or the operating system.
> Can be used to perform cleanups for interruptions by the user or other actions.
> More information: <https://manned.org/trap>.

## 中文介绍

> 在进程或操作系统接收到信号后自动执行命令。
> 可用于对用户中断或其他操作执行清理。
> 更多信息：<https://manned.org/trap>.

## Command examples

- EN: List available signals to set traps for:

`trap -l`

- 中文：列出设置 trap 的可用信号：

`trap -l`

- EN: List active traps for the current shell:

`trap -p`

- 中文：列出当前 shell 程序的活动 trap 程序：

`trap -p`

- EN: Set a trap to execute commands when one or more signals are detected:

`trap 'echo "Caught signal {{SIGHUP}}"' {{SIGHUP}}`

- 中文：设置 trap 以在检测到一个或多个信号时执行命令：

`trap 'echo "检测到信号 {{SIGHUP}}"' {{SIGHUP}}`

- EN: Remove active traps:

`trap - {{SIGHUP}} {{SIGINT}}`

- 中文：移除活动 trap：

`trap - {{SIGHUP}} {{SIGINT}}`
