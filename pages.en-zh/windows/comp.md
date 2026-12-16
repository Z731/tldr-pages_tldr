# comp

## English introduction

> Compare the contents of two files or sets of files.
> Use wildcards (*) to compare sets of files.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/comp>.

## 中文介绍

> 比较两个文件或文件集的内容。
> 使用通配符（*）来比较文件集。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/comp>.

## Command examples

- EN: Compare files interactively:

`comp`

- 中文：交互式比较文件：

`comp`

- EN: Compare two specified files:

`comp {{path/to/file_1}} {{path/to/file_2}}`

- 中文：比较两个指定的文件：

`comp {{文件 1 的路径}} {{文件 2 的路径}}`

- EN: Compare two sets of files:

`comp {{path/to/directory_1/*}} {{path/to/directory_2/*}}`

- 中文：比较两个文件集：

`comp {{目录 1/*}} {{目录 2/*}}`

- EN: Display differences in decimal format:

`comp /d {{path/to/file_1}} {{path/to/file_2}}`

- 中文：以十进制格式显示差异：

`comp /d {{文件 1 的路径}} {{文件 2 的路径}}`

- EN: Display differences in ASCII format:

`comp /a {{path/to/file_1}} {{path/to/file_2}}`

- 中文：以 ASCII 字符显示差异：

`comp /a {{文件 1 的路径}} {{文件 2 的路径}}`

- EN: Display line numbers for differences:

`comp /l {{path/to/file_1}} {{path/to/file_2}}`

- 中文：显示不同的行数：

`comp /l {{文件 1 的路径}} {{文件 2 的路径}}`

- EN: Compare files case-insensitively:

`comp /c {{path/to/file_1}} {{path/to/file_2}}`

- 中文：比较文件时不区分大小写：

`comp /c {{文件 1 的路径}} {{文件 2 的路径}}`

- EN: Compare only the first 5 lines of each file:

`comp /n={{5}} {{path/to/file_1}} {{path/to/file_2}}`

- 中文：只比较每个文件前 5 行的内容：

`comp /n={{5}} {{文件 1 的路径}} {{文件 2 的路径}}`
