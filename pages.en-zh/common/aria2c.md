# aria2c

## English introduction

> Fast download utility.
> Supports HTTP(S), FTP, SFTP, BitTorrent, and Metalink.
> More information: <https://aria2.github.io>.

## 中文介绍

> 快速下载工具。
> 支持 HTTP(S), FTP, SFTP, BitTorrent, and Metalink.
> 更多信息：<https://aria2.github.io>.

## Command examples

- EN (no matching Chinese example): Download a specific URI to a file:

`aria2c "{{url}}"`

- EN (no matching Chinese example): Download a file from a URI with a specific output name:

`aria2c --out={{path/to/file}} "{{url}}"`

- EN: Download multiple different files in parallel:

`aria2c --force-sequential {{false}} "{{url1 url2 ...}}"`

- 中文：下载一个 URI 到文件：

`aria2c {{url}}`

- EN (no matching Chinese example): Download from multiple sources with each URI pointing to the same file:

`aria2c "{{url1 url2 ...}}"`

- EN (no matching Chinese example): Download the URIs listed in a file with a specific number of parallel downloads:

`aria2c --input-file={{path/to/file}} --max-concurrent-downloads={{number_of_downloads}}`

- EN (no matching Chinese example): Download with multiple connections:

`aria2c --split={{number_of_connections}} "{{url}}"`

- 中文（无匹配英文示例）：从多个源处下载一个资源：

`aria2c {{url_1}} {{url_2}}`

- 中文（无匹配英文示例）：通过保存在一个文件中的 URL 列表来下载资源：

`aria2c -i {{文件名}}`

- 中文（无匹配英文示例）：使用多个连接下载资源：

`aria2c -s {{连接数量}} {{url}}`

- EN: FTP download with username and password:

`aria2c --ftp-user={{username}} --ftp-passwd={{password}} "{{url}}"`

- 中文：通过带用户名密码验证的 FTP 协议下载资源：

`aria2c --ftp-user={{用户名}} --ftp-passwd={{密码}} {{url}}`

- EN: Limit download speed in bytes/s:

`aria2c --max-download-limit={{speed}} "{{url}}"`

- 中文：限制下载速度（bytes/s）：

`aria2c --max-download-limit={{速度}} {{url}}`
