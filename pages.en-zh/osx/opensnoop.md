# opensnoop

## English

> Tool that tracks file opens on your system.
> More information: <https://ss64.com/osx/opensnoop.html>.

- Print all file opens as they occur:

`sudo opensnoop`

- Track all file opens by a process by name:

`sudo opensnoop -n "{{process_name}}"`

- Track all file opens by a process by PID:

`sudo opensnoop -p {{PID}}`

- Track which processes open a specified file:

`sudo opensnoop -f {{path/to/file}}`

## 中文

> 跟踪系统中打开的文件标识符。
> 更多信息：<https://ss64.com/osx/opensnoop.html>.

- 输出当前系统内被打开的所有文件：

`sudo opensnoop`

- 跟踪给定进程名，打开的所有文件：

`sudo opensnoop -n {{进程名}}`

- 跟踪给定 PID（进程号），打开的所有文件：

`sudo opensnoop -p {{PID 进程号}}`

- 跟踪打开了指定文件的继承：

`sudo opensnoop -f {{路径 / 文件}}`
