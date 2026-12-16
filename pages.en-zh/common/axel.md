# axel

## English introduction

> Download accelerator.
> Supports HTTP, HTTPS, and FTP.
> More information: <https://github.com/axel-download-accelerator/axel>.

## 中文介绍

> 一款下载加速器。
> 支持 HTTP、HTTPS 和 FTP.
> 更多信息：<https://github.com/axel-download-accelerator/axel>.

## Command examples

- EN: Download a URL to a file:

`axel {{url}}`

- 中文：链接下载：

`axel {{超链接}}`

- EN: Download and specify filename:

`axel {{url}} -o {{path/to/file}}`

- 中文：链接下载，指定文件名：

`axel {{超链接}} -o {{文件名称}}`

- EN: Download with multiple connections:

`axel -n {{connections_num}} {{url}}`

- 中文：多连接数下载：

`axel -n {{连接数量}} {{超链接}}`

- EN: Search for mirrors:

`axel -S {{mirrors_num}} {{url}}`

- 中文：查询镜像：

`axel -S {{镜像数量}} {{超链接}}`

- EN: Limit download speed (bytes per second):

`axel -s {{speed}} {{url}}`

- 中文：限制下载速度（字节 bite 每秒）：

`axel -s {{字节数}} {{超链接}}`
