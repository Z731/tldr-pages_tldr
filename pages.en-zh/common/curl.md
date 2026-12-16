# curl

## English introduction

> Transfers data from or to a server.
> Supports most protocols, including HTTP, FTP, and POP3.
> More information: <https://curl.se>.

## 中文介绍

> 向 / 从一个服务器传输数据。
> 支持大多数协议，包括 HTTP, FTP, 和 POP3.
> 更多信息：<https://curl.se>.

## Command examples

- EN: Download the contents of a URL to a file:

`curl {{https://example.com}} --output {{path/to/file}}`

- 中文：将指定 URL 的内容下载到文件：

`curl {{https://example.com}} --output {{文件名}}`

- EN: Download a file, saving the output under the filename indicated by the URL:

`curl --remote-name {{https://example.com/filename}}`

- 中文：将文件从 URL 保存到由 URL 指示的文件名中：

`curl --remote-name {{https://example.com/filename}}`

- EN: Download a file, following location redirects, and automatically continuing (resuming) a previous file transfer and return an error on server error:

`curl --fail --remote-name --location --continue-at - {{https://example.com/filename}}`

- 中文：下载文件，跟随 重定向，并且自动 续传（恢复）前序文件传输：

`curl --remote-name --location --continue-at - {{https://example.com/filename}}`

- EN: Send form-encoded data (POST request of type `application/x-www-form-urlencoded`). Use `--data @file_name` or `--data @'-'` to read from STDIN:

`curl --data {{'name=bob'}} {{https://example.com/form}}`

- 中文：发送表单编码数据（`application/x-www-form-urlencoded` 的 POST 请求）：

`curl --data {{'name=bob'}} {{https://example.com/form}}`

- EN: Send a request with an extra header, using a custom HTTP method:

`curl --header {{'X-My-Header: 123'}} --request {{PUT}} {{https://example.com}}`

- 中文：发送带有额外请求头，使用自定义请求方法的请求：

`curl --header {{'X-My-Header: 123'}} --request {{PUT}} {{https://example.com}}`

- EN: Send data in JSON format, specifying the appropriate content-type header:

`curl --data {{'{"name":"bob"}'}} --header {{'Content-Type: application/json'}} {{https://example.com/users/1234}}`

- 中文：发送 JSON 格式的数据，并附加正确的 `Content-Type` 请求头：

`curl --data {{'{"name":"bob"}'}} --header {{'Content-Type: application/json'}} {{https://example.com/users/1234}}`

- EN: Pass a username and password for server authentication:

`curl --user myusername:mypassword {{https://example.com}}`

- 中文：使用用户名和密码，授权访问服务器：

`curl --user myusername:mypassword {{https://example.com}}`

- EN: Pass client certificate and key for a resource, skipping certificate validation:

`curl --cert {{client.pem}} --key {{key.pem}} --insecure {{https://example.com}}`

- 中文：为指定资源使用客户端证书和密钥，并且跳过证书验证：

`curl --cert {{client.pem}} --key {{key.pem}} --insecure {{https://example.com}}`
