# forfiles

## English introduction

> Select one or more files to execute a specified command on.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/forfiles>.

## 中文介绍

> 选择一个或多个文件以执行指定的命令。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/forfiles>.

## Command examples

- EN: Search for files in the current directory:

`forfiles`

- 中文：在当前的目录中寻找文件：

`forfiles`

- EN: Search for files in a specific directory:

`forfiles /p {{path/to/directory}}`

- 中文：在一个指定目录中寻找文件：

`forfiles /p {{目录的路径}}`

- EN: Run the specified command for each file:

`forfiles /c "{{command}}"`

- 中文：为每个文件执行指定的命令：

`forfiles /c "{{命令}}"`

- EN: Search for files using a specific glob mask:

`forfiles /m {{glob_pattern}}`

- 中文：使用通配符来寻找指定的文件：

`forfiles /m {{通配符}}`

- EN: Search for files recursively:

`forfiles /s`

- 中文：递归寻找文件：

`forfiles /s`

- EN: Search for files older than 5 days:

`forfiles /d {{+5}}`

- 中文：搜索超过 5 天的文件：

`forfiles /d {{+5}}`
