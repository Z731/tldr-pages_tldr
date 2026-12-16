# del

## English

> Delete one or more files.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/del>.

- Delete one or more space-separated files or patterns:

`del {{file_pattern}}`

- Prompt for confirmation before deleting each file:

`del {{file_pattern}} /p`

- Force the deletion of read-only files:

`del {{file_pattern}} /f`

- Recursively delete file(s) from all subdirectories:

`del {{file_pattern}} /s`

- Do not prompt when deleting files based on a global wildcard:

`del {{file_pattern}} /q`

- Display the help and list available attributes:

`del /?`

- Delete files based on specified attributes:

`del {{file_pattern}} /a {{attribute}}`

## 中文

> 删除一个或多个文件。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/del>.

- 删除一个或多个以空格分隔的文件：

`del {{文件 文件 ..}}`

- 在删除每个文件之前提示确认：

`del {{文件}} /p`

- 强制删除只读文件：

`del {{文件}} /f`

- 递归删除所有子目录中的文件：

`del {{文件}} /s`

- 在基于全局通配符删除文件时不提示确认：

`del {{文件}} /q`

- 显示帮助和所有的属性列表：

`del /?`

- 根据指定的属性删除文件：

`del {{文件}} /a {{属性}}`
