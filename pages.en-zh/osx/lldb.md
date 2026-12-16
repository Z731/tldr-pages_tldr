# lldb

## English introduction

> The LLVM Low-Level Debugger.
> More information: <https://lldb.llvm.org/man/lldb.html>.

## 中文介绍

> LLVM 低级调试器。
> 更多信息：<https://lldb.llvm.org/man/lldb.html>.

## Command examples

- EN (no matching Chinese example): Debug an executable:

`lldb "{{executable}}"`

- 中文（无匹配英文示例）：调试可执行文件：

`lldb {{可执行的命令}}`

- EN: Attach `lldb` to a running process with a given PID:

`lldb -p {{pid}}`

- 中文：将 `lldb` 附加到具有给定 PID 的正在运行的进程：

`lldb -p {{进程号 PID}}`

- EN: Wait for a new process to launch with a given name, and attach to it:

`lldb -w -n "{{process_name}}"`

- 中文：等待使用给定名称的进程启动，然后附加到该进程上：

`lldb -w -n {{进程名}}`
