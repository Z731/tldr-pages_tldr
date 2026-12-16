# ditto

## English introduction

> Copy files and directories.
> More information: <https://ss64.com/osx/ditto.html>.

## 中文介绍

> 复制文件和目录。
> 更多信息：<https://ss64.com/osx/ditto.html>.

## Command examples

- EN: Overwrite contents of destination directory with contents of source directory:

`ditto {{path/to/source}} {{path/to/destination}}`

- 中文：用源目录的内容覆盖目标目录的内容：

`ditto {{源文件路径}} {{目标文件路径}}`

- EN: Print a line to the Terminal window for every file that's being copied:

`ditto -V {{path/to/source}} {{path/to/destination}}`

- 中文：为复制的每个文件打印一行到终端窗口：

`ditto -V {{源文件路径}} {{目标文件路径}}`

- EN: Copy a given file or directory, while retaining the original file permissions:

`ditto -rsrc {{path/to/source}} {{path/to/destination}}`

- 中文：复制给定的文件或目录，同时保留原始文件权限：

`ditto -rsrc {{源文件路径}} {{目标文件路径}}`
