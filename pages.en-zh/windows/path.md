# path

## English introduction

> Display or set the search path for executable files.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/path>.

## 中文介绍

> 显示或设置可执行文件的搜索路径。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/path>.

## Command examples

- EN: Display the current path:

`path`

- 中文：显示当前的路径：

`path`

- EN: Set the path to one or more semicolon-separated directories:

`path {{path/to/directory(s)}}`

- 中文：将路径设置为一个或多个以分号分隔的目录：

`path {{目录的路径 1[; 目录的路径 2]}}`

- EN: Append a new directory to the original path:

`path {{path/to/directory}};%path%`

- 中文：将新的目录添加到源路径后：

`path {{目录的路径}};%path%`

- EN: Set command prompt to only search the current directory for executables:

`path ;`

- 中文：将命令提示符设置为仅搜索当前目录中的可执行文件：

`path ;`
