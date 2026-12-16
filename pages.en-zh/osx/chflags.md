# chflags

## English introduction

> Change file or directory flags.
> More information: <https://ss64.com/osx/chflags.html>.

## 中文介绍

> 更改文件或文件夹的标志。
> 更多信息：<https://ss64.com/osx/chflags.html>.

## Command examples

- EN: Set the `hidden` flag for a file:

`chflags {{hidden}} {{path/to/file}}`

- 中文：给文件设置 hidden（隐藏）标签：

`chflags {{hidden}} {{文件路径}}`

- EN: Unset the `hidden` flag for a file:

`chflags {{nohidden}} {{path/to/file}}`

- 中文：取消文件的 hidden 标签：

`chflags {{hidden}} {{文件路径}}`

- EN: Recursively set the `uchg` flag for a directory:

`chflags -R {{uchg}} {{path/to/directory}}`

- 中文：递归地给文件夹中每个文件设置 uchg 标志：

`chflags -R {{uchg}} {{文件夹路径}}`

- EN: Recursively unset the `uchg` flag for a directory:

`chflags -R {{nouchg}} {{path/to/directory}}`

- 中文：递归地撤销文件夹中每个文件设置的 uchg 标志：

`chflags -R {{nouchg}} {{文件夹路径}}`
