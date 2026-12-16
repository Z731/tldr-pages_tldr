# where

## English introduction

> Display the location of files that match the search pattern.
> Defaults to current work directory and paths in the PATH environment variable.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/where>.

## 中文介绍

> 显示与搜索模式匹配的文件的位置。
> 在默认情况下，搜索是在当前目录和 PATH 环境变量指定的路径中执行的。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/where>.

## Command examples

- EN: Display the location of file pattern:

`where {{file_pattern}}`

- 中文：显示匹配的文件的位置：

`where {{文件模式}}`

- EN: Display the location of file pattern including file size and date:

`where /T {{file_pattern}}`

- 中文：显示匹配的文件的位置、大小和日期：

`where /T {{文件模式}}`

- EN: Recursively search for file pattern at specified path:

`where /R {{path/to/directory}} {{file_pattern}}`

- 中文：在指定的路径下递归搜索要匹配的文件：

`where /R {{目录的路径}} {{文件模式}}`

- EN: Silently return the error code for the location of the file pattern:

`where /Q {{file_pattern}}`

- 中文：只返回退出代码，不显示匹配文件列表：

`where /Q {{文件模式}}`
