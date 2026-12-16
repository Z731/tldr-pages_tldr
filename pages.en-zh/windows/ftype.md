# ftype

## English introduction

> Display or modify file types used for file extension association.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/ftype>.

## 中文介绍

> 显示或修改用于文件扩展名关联的文件类型。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/ftype>.

## Command examples

- EN: Display a list of all file types:

`ftype`

- 中文：显示所有文件类型的列表：

`ftype`

- EN: Display the associated program for a specific file type:

`ftype {{file_type}}`

- 中文：显示特定文件类型的关联程序：

`ftype {{文件类型}}`

- EN: Set the associated program for a specific file type:

`ftype {{file_type}}="{{path/to/executable_command}}"`

- 中文：设置特定文件类型的关联程序：

`ftype {{文件类型}}="{{可执行命令的路径}}"`
