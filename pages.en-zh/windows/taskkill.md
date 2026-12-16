# taskkill

## English introduction

> Terminate a process by its process ID or name.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/taskkill>.

## 中文介绍

> 按进程 id 或进程名终止进程。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/taskkill>.

## Command examples

- EN: Terminate a process by its ID:

`taskkill /pid {{process_id}}`

- 中文：通过进程 id 终止进程：

`taskkill /pid {{进程 id}}`

- EN: Terminate a process by its name:

`taskkill /im {{process_name}}`

- 中文：通过进程名终止进程：

`taskkill /im {{进程名}}`

- EN: Forcefully terminate a specified process:

`taskkill /pid {{process_id}} /f`

- 中文：强制终止一个指定的进程：

`taskkill /pid {{进程名}} /f`

- EN: Terminate a process and its child processes:

`taskkill /im {{process_name}} /t`

- 中文：终止一个进程及其子进程：

`taskkill /im {{进程名}} /t`

- EN: Terminate a process on a remote machine:

`taskkill /pid {{process_id}} /s {{remote_name}}`

- 中文：终止远程计算机上的进程：

`taskkill /pid {{进程 id}} /s {{远程主机名}}`

- EN: Display information about the usage of the command:

`taskkill /?`

- 中文：显示命令的帮助信息：

`taskkill /?`
