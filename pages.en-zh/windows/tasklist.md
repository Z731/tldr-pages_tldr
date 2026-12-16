# tasklist

## English

> Display a list of currently running processes on a local or remote machine.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/tasklist>.

- Display currently running processes:

`tasklist`

- Display running processes in a specified output format:

`tasklist /fo {{table|list|csv}}`

- Display running processes using the specified `.exe` or `.dll` file name:

`tasklist /m {{module_pattern}}`

- Display processes running on a remote machine:

`tasklist /s {{remote_name}} /u {{username}} /p {{password}}`

- Display services using each process:

`tasklist /svc`

## 中文

> 显示本地或远程计算机上当前正在运行的进程的列表。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/tasklist>.

- 显示当前正在运行的进程：

`tasklist`

- 使用指定的格式显示当前进程列表：

`tasklist /fo {{table|list|csv}}`

- 已匹配的方式（.exe, .dll）显示当前运行的进程：

`tasklist /m {{匹配模式}}`

- 显示在远程计算机上运行的进程：

`tasklist /s {{远程主机名}} /u {{用户名}} /p {{密码}}`

- 显示每个进程中的服务信息：

`tasklist /svc`
