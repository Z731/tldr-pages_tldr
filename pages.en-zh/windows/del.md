# del

## English introduction

> Delete one or more files.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/del>.

## 中文介绍

> 删除一个或多个文件。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/del>.

## Command examples

- EN: Delete one or more space-separated files or patterns:

`del {{file_pattern}}`

- 中文：删除一个或多个以空格分隔的文件：

`del {{文件 文件 ..}}`

- EN: Prompt for confirmation before deleting each file:

`del {{file_pattern}} /p`

- 中文：在删除每个文件之前提示确认：

`del {{文件}} /p`

- EN: Force the deletion of read-only files:

`del {{file_pattern}} /f`

- 中文：强制删除只读文件：

`del {{文件}} /f`

- EN: Recursively delete file(s) from all subdirectories:

`del {{file_pattern}} /s`

- 中文：递归删除所有子目录中的文件：

`del {{文件}} /s`

- EN: Do not prompt when deleting files based on a global wildcard:

`del {{file_pattern}} /q`

- 中文：在基于全局通配符删除文件时不提示确认：

`del {{文件}} /q`

- EN: Display the help and list available attributes:

`del /?`

- 中文：显示帮助和所有的属性列表：

`del /?`

- EN: Delete files based on specified attributes:

`del {{file_pattern}} /a {{attribute}}`

- 中文：根据指定的属性删除文件：

`del {{文件}} /a {{属性}}`
