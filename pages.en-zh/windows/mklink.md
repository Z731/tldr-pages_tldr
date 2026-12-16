# mklink

## English

> Create symbolic links.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/mklink>.

- Create a symbolic link to a file:

`mklink {{path/to/link}} {{path/to/source_file}}`

- Create a symbolic link to a directory:

`mklink /d {{path/to/link}} {{path/to/source_directory}}`

- Create a hard link to a file:

`mklink /h {{path/to/link}} {{path/to/source_file}}`

- Create a directory junction:

`mklink /j {{path/to/link}} {{path/to/source_file}}`

## 中文

> 创建符号链接。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/mklink>.

- 创建指向文件的符号链接：

`mklink {{链接文件的路径}} {{源文件路径}}`

- 创建指向目录的符号链接：

`mklink /d {{链接文件的路径}} {{源目录路径}}`

- 创建指向文件的硬链接：

`mklink /h {{链接文件的路径}} {{源目录路径}}`

- 创建目录链接：

`mklink /j {{链接文件的路径}} {{源目录路径}}`
