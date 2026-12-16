# tree

## English introduction

> Display a graphical tree of the directory structure for a path.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/tree>.

## 中文介绍

> 以目录树的形式显示指定目录的所有文件夹和文件。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/tree>.

## Command examples

- EN: Display the tree for the current directory:

`tree`

- 中文：显示当前目录的目录树：

`tree`

- EN: Display the tree for a specific directory:

`tree {{path/to/directory}}`

- 中文：显示指定目录的目录树：

`tree {{目录的路径}}`

- EN: Display the tree for a directory including files:

`tree {{path/to/directory}} /f`

- 中文：显示目录中文件的目录树：

`tree {{目录的路径}} /f`

- EN: Display the tree using ASCII characters instead of extended characters:

`tree {{path/to/directory}} /a`

- 中文：使用 ASCII 字符而不是扩展字符显示目录树：

`tree {{目录的路径}} /a`
