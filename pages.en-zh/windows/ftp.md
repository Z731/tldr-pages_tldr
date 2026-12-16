# ftp

## English introduction

> Interactively transfer files between a local and remote FTP server.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/ftp>.

## 中文介绍

> 在本地和远程 FTP 服务器之间交互式传输文件。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/ftp>.

## Command examples

- EN: Connect to a remote FTP server interactively:

`ftp {{host}}`

- 中文：交互式连接一个远程的 FTP 服务：

`ftp {{主机名}}`

- EN: Log in as an anonymous user:

`ftp -A {{host}}`

- 中文：匿名登录：

`ftp -A {{主机名}}`

- EN: Disable automatic login upon initial connection:

`ftp -n {{host}}`

- 中文：初始连接时禁用自动登录：

`ftp -n {{主机名}}`

- EN: Run a file containing a list of FTP commands:

`ftp -s:{{path/to/file}} {{host}}`

- 中文：运行包含 FTP 命令列表的文件：

`ftp -s:{{文件的路径}} {{主机名}}`

- EN: Download multiple files (glob expression):

`mget {{*.png}}`

- 中文：下载多个文件（通配符表达式）：

`mget {{*.png}}`

- EN: Upload multiple files (glob expression):

`mput {{*.zip}}`

- 中文：上传多个文件（通配符表达式）：

`mput {{*.zip}}`

- EN: Delete multiple files on the remote server:

`mdelete {{*.txt}}`

- 中文：在远程服务器上删除多个文件：

`mdelete {{*.txt}}`

- EN: Display detailed help:

`ftp --help`

- 中文：显示详细的帮助：

`ftp --help`
