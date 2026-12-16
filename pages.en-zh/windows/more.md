# more

## English introduction

> Display paginated output from `stdin` or a file.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/more>.

## 中文介绍

> 分页显示标准输入或文件的输出。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/more>.

## Command examples

- EN: Display paginated output from `stdin`:

`{{echo test}} | more`

- 中文：分页显示标准输入的输出：

`{{echo test}} | more`

- EN: Display paginated output from one or more files:

`more {{path/to/file}}`

- 中文：分页显示一个或多个文件的内容：

`more {{文件的路径}}`

- EN: Convert tabs to the specified number of spaces:

`more {{path/to/file}} /t{{spaces}}`

- 中文：将制表符转换为指定的空格数：

`more {{文件的路径}} /t{{空格数}}`

- EN: Clear the screen before displaying the page:

`more {{path/to/file}} /c`

- 中文：显示内容前先清屏：

`more {{文件的路径}} /c`

- EN: Display the output starting at line 5:

`more {{path/to/file}} +{{5}}`

- 中文：从第 5 行开始显示输出：

`more {{文件的路径}} +{{5}}`

- EN: Enable extended interactive mode (see help for usage):

`more {{path/to/file}} /e`

- 中文：启用扩展交互模式（请参阅使用帮助）：

`more {{文件的路径}} /e`

- EN: Display full usage information:

`more /?`

- 中文：显示全部帮助信息：

`more /?`
