# fc

## English

> Compare the differences between two files or sets of files.
> Use wildcards (*) to compare sets of files.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/fc>.

- Compare 2 specified files:

`fc {{path/to/file_1}} {{path/to/file_2}}`

- Perform a case-insensitive comparison:

`fc /c {{path/to/file_1}} {{path/to/file_2}}`

- Compare files as Unicode text:

`fc /u {{path/to/file_1}} {{path/to/file_2}}`

- Compare files as ASCII text:

`fc /l {{path/to/file_1}} {{path/to/file_2}}`

- Compare files as binary:

`fc /b {{path/to/file_1}} {{path/to/file_2}}`

- Disable tab-to-space expansion:

`fc /t {{path/to/file_1}} {{path/to/file_2}}`

- Compress whitespace (tabs and spaces) for comparisons:

`fc /w {{path/to/file_1}} {{path/to/file_2}}`

## 中文

> 比较两个文件或文件集之间的差异。
> 使用通配符（*）来比较文件集。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/fc>.

- 比较两个指定的文件：

`fc {{文件 1 的路径}} {{文件 2 的路径}}`

- 比较时不区分大小写：

`fc /c {{文件 1 的路径}} {{文件 2 的路径}}`

- 将文件作为 Unicode 文本来进行比较：

`fc /u {{文件 1 的路径}} {{文件 2 的路径}}`

- 将文件作为 ASCII 文本来进行比较：

`fc /l {{文件 1 的路径}} {{文件 2 的路径}}`

- 将文件作为二进制来比较：

`fc /b {{文件 1 的路径}} {{文件 2 的路径}}`

- 禁用制表符到空格的扩展：

`fc /t {{文件 1 的路径}} {{文件 2 的路径}}`

- 压缩空格（制表符和空格）进行比较：

`fc /w {{文件 1 的路径}} {{文件 2 的路径}}`
