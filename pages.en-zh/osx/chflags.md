# chflags

## English

> Change file or directory flags.
> More information: <https://ss64.com/osx/chflags.html>.

- Set the `hidden` flag for a file:

`chflags {{hidden}} {{path/to/file}}`

- Unset the `hidden` flag for a file:

`chflags {{nohidden}} {{path/to/file}}`

- Recursively set the `uchg` flag for a directory:

`chflags -R {{uchg}} {{path/to/directory}}`

- Recursively unset the `uchg` flag for a directory:

`chflags -R {{nouchg}} {{path/to/directory}}`

## 中文

> 更改文件或文件夹的标志。
> 更多信息：<https://ss64.com/osx/chflags.html>.

- 给文件设置 hidden（隐藏）标签：

`chflags {{hidden}} {{文件路径}}`

- 取消文件的 hidden 标签：

`chflags {{hidden}} {{文件路径}}`

- 递归地给文件夹中每个文件设置 uchg 标志：

`chflags -R {{uchg}} {{文件夹路径}}`

- 递归地撤销文件夹中每个文件设置的 uchg 标志：

`chflags -R {{nouchg}} {{文件夹路径}}`
