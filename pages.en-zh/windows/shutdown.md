# shutdown

## English introduction

> A tool for shutting down, restarting or logging off a machine.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/shutdown>.

## 中文介绍

> 用于关闭，重新启动或注销计算机的工具。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/shutdown>.

## Command examples

- EN: Shutdown the current machine:

`shutdown /s`

- 中文：关闭当前的计算机：

`shutdown /s`

- EN (no matching Chinese example): Shutdown the current machine force-closing all apps:

`shutdown /s /f`

- EN: Restart the current machine immediately:

`shutdown /r /t 0`

- 中文：重启当前的计算机：

`shutdown /r`

- EN: Hibernate the current machine:

`shutdown /h`

- 中文：休眠当前的计算机：

`shutdown /h`

- EN: Log off the current machine:

`shutdown /l`

- 中文：注销当前的计算机：

`shutdown /l`

- EN: Specify a timeout in seconds to wait before shutting down:

`shutdown /s /t {{seconds}}`

- 中文：指定在关闭之前等待的时间（以秒为单位）：

`shutdown /s /t {{秒}}`

- 中文（无匹配英文示例）：指定一个关机的理由：

`shutdown /s /c "{{理由}}"`

- EN: Abort a shutdown sequence whose timeout is yet to expire:

`shutdown /a`

- 中文：在超时之前取消关机指令：

`shutdown /a`

- EN: Shutdown a remote machine:

`shutdown /m {{\\hostname}}`

- 中文：关闭远程的计算机：

`shutdown /m {{\\ 主机名}}`
