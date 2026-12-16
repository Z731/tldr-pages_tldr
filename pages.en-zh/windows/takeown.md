# takeown

## English introduction

> Take ownership of a file or directory.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/takeown>.

## 中文介绍

> 取得文件或目录的所有权。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/takeown>.

## Command examples

- EN: Take ownership of the specified file:

`takeown /f {{path/to/file}}`

- 中文：取得指定文件的所有权：

`takeown /f {{路径/文件}}`

- EN: Take ownership of the specified directory:

`takeown /d {{path/to/directory}}`

- 中文：取得指定目录的所有权：

`takeown /d {{路径/目录}}`

- EN: Take ownership of the specified directory and all subdirectories:

`takeown /r /d {{path/to/directory}}`

- 中文：取得指定目录和所有子目录的所有权：

`takeown /r /d {{路径/目录}}`

- EN: Change ownership to the Administrator group instead of the current user:

`takeown /a /f {{path/to/file}}`

- 中文：将所有权更改为管理员组，而不是当前用户：

`takeown /a /f {{路径/文件}}`
