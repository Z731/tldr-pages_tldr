# find

## English introduction

> Find a specified string in one or more files.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/find>.

## 中文介绍

> 在一个或多个文件里查找指定字符串。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/find>.

## Command examples

- EN: Find lines that contain a specified string:

`find "{{string}}" {{path/to/file_or_directory}}`

- 中文：查找包含指定字符串的行：

`find {{字符串}} {{文件或目录的路径}}`

- EN: Display lines that do not contain the specified string:

`find "{{string}}" {{path/to/file_or_directory}} /v`

- 中文：查找不包含指定字符串的行：

`find {{字符串}} {{文件或目录的路径}} /v`

- EN: Display the count of lines that contain the specified string:

`find "{{string}}" {{path/to/file_or_directory}} /c`

- 中文：显示包含指定字符串的行的总数：

`find {{字符串}} {{文件或目录的路径}} /c`

- EN: Display line numbers with the list of lines:

`find "{{string}}" {{path/to/file_or_directory}} /n`

- 中文：显示匹配的行的行数：

`find {{字符串}} {{文件或目录的路径}} /n`
