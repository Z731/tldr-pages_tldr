# rmdir

## English introduction

> Remove a directory and its contents.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/rmdir>.

## 中文介绍

> 删除一个目录和其中的内容。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/rmdir>.

## Command examples

- EN: Remove an empty directory:

`rmdir {{path/to/directory}}`

- 中文：删除一个空目录：

`rmdir {{目录的路径}}`

- EN: Remove a directory and its contents recursively:

`rmdir {{path/to/directory}} /s`

- 中文：递归删除一个目录及其中的内容：

`rmdir {{目录的路径}} /s`

- EN: Remove a directory and its contents recursively without prompting:

`rmdir {{path/to/directory}} /s /q`

- 中文：在没有提示的情况下递归删除目录及其内容：

`rmdir {{path/to/directory}} /s /q`
