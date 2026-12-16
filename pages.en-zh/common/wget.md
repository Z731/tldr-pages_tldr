# wget

## English introduction

> Download files from the Web.
> Supports HTTP, HTTPS, and FTP.
> More information: <https://www.gnu.org/software/wget>.

## 中文介绍

> 从网络上下载文件。
> 支持 HTTP, HTTPS, 和 FTP.
> 更多信息：<https://www.gnu.org/software/wget>.

## Command examples

- EN: Download the contents of a URL to a file (named "foo" in this case):

`wget {{https://example.com/foo}}`

- 中文：将该 URL 的内容下载到文件中（在这个例子中文件名为 "foo"）：

`wget {{https://example.com/foo}}`

- EN: Download the contents of a URL to a file (named "bar" in this case):

`wget --output-document {{bar}} {{https://example.com/foo}}`

- 中文：将该 URL 的内容下载到文件中（在这个例子中文件名为 "bar"）：

`wget --output-document {{bar}} {{https://example.com/foo}}`

- EN: Download a single web page and all its resources with 3-second intervals between requests (scripts, stylesheets, images, etc.):

`wget --page-requisites --convert-links --wait=3 {{https://example.com/somepage.html}}`

- 中文：以每三秒一个请求的速度下载一个网页和其所有资源（脚本，样式表，图片等等）：

`wget --page-requisites --convert-links --wait=3 {{https://example.com/somepage.html}}`

- EN: Download all listed files within a directory and its sub-directories (does not download embedded page elements):

`wget --mirror --no-parent {{https://example.com/somepath/}}`

- 中文：从一个目录中下载所有列出的文件和其所有子文件夹（不下载内嵌网页）：

`wget --mirror --no-parent {{https://example.com/somepath/}}`

- EN: Limit the download speed and the number of connection retries:

`wget --limit-rate={{300k}} --tries={{100}} {{https://example.com/somepath/}}`

- 中文：限制下载速度和重试次数：

`wget --limit-rate={{300k}} --tries={{100}} {{https://example.com/somepath/}}`

- EN: Download a file from an HTTP server using Basic Auth (also works for FTP):

`wget --user={{username}} --password={{password}} {{https://example.com}}`

- 中文：使用基本授权来从 HTTP/FTP 服务器中下载文件：

`wget --user={{username}} --password={{password}} {{https://example.com}}`

- EN: Continue an incomplete download:

`wget --continue {{https://example.com}}`

- 中文：继续一个未完成的下载任务：

`wget --continue {{https://example.com}}`

- EN: Download all URLs stored in a text file to a specific directory:

`wget --directory-prefix {{path/to/directory}} --input-file {{URLs.txt}}`

- 中文：将指定文件中所有列出的 URL 下载到一个目录中：

`wget --directory-prefix {{path/to/directory}} --input-file {{URLs.txt}}`
