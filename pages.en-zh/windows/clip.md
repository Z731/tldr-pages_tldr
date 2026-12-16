# clip

## English introduction

> Copy input content to the Windows clipboard.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/clip>.

## 中文介绍

> 将输入的内容复制到 Windows 的剪贴板。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/clip>.

## Command examples

- EN: Pipe command-line output to the Windows clipboard:

`{{dir}} | clip`

- 中文：用管道将命令的输出内容复制到 Windows 剪贴板：

`{{dir}} | clip`

- EN: Copy the contents of a file to the Windows clipboard:

`clip < {{path/to/file.ext}}`

- 中文：将一个文件中的内容复制到 Windows 剪贴板：

`clip < {{文件的路径}}`

- EN (no matching Chinese example): Copy text with a trailing newline to the Windows clipboard:

`echo {{some text}} | clip`

- EN (no matching Chinese example): Copy text without a trailing newline to the Windows clipboard:

`echo | set /p="some text" | clip`
