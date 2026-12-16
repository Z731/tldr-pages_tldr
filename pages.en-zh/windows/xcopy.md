# xcopy

## English introduction

> Copy files and directory trees.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/xcopy>.

## 中文介绍

> 复制文件和目录树。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/xcopy>.

## Command examples

- EN: Copy the file(s) to the specified destination:

`xcopy {{path/to/file_or_directory}} {{path/to/destination}}`

- 中文：复制文件到指定的路径：

`xcopy {{被复制的目录路径}} {{目标路径}}`

- EN: List files that will be copied before copying:

`xcopy {{path/to/file_or_directory}} {{path/to/destination}} /p`

- 中文：列出在复制前将要被复制的文件：

`xcopy {{文件或目录的路径}} {{目标路径}} /p`

- EN: Copy the directory structure only, excluding files:

`xcopy {{path/to/file_or_directory}} {{path/to/destination}} /t`

- 中文：仅复制目录结构，不包括文件：

`xcopy {{文件或目录的路径}} {{目标路径}} /t`

- EN: Include empty directories when copying:

`xcopy {{path/to/file_or_directory}} {{path/to/destination}} /e`

- 中文：复制时包含空目录：

`xcopy {{文件或目录的路径}} {{目标路径}} /e`

- EN: Keep the source ACL in the destination:

`xcopy {{path/to/file_or_directory}} {{path/to/destination}} /o`

- 中文：复制文件时保留 ACL 信息：

`xcopy {{文件或目录的路径}} {{目标路径}} /o`

- EN: Allow resuming when network connection is lost:

`xcopy {{path/to/file_or_directory}} {{path/to/destination}} /z`

- 中文：网络连接丢失时允许恢复：

`xcopy {{文件或目录的路径}} {{目标路径}} /z`

- EN: Disable the prompt when the file exists in the destination:

`xcopy {{path/to/file_or_directory}} {{path/to/destination}} /y`

- 中文：当文件存在于目标路径中时禁用提示：

`xcopy {{文件或目录的路径}} {{目标路径}} /y`

- EN: Display detailed usage information:

`xcopy /?`

- 中文：显示详细的使用帮助：

`xcopy /?`
