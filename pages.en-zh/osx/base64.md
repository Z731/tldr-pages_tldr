# base64

## English introduction

> Encode and decode using Base64 representation.
> More information: <https://www.unix.com/man-page/osx/1/base64/>.

## 中文介绍

> 使用 Base64 来进行编码和解码。
> 更多信息：<https://www.unix.com/man-page/osx/1/base64/>.

## Command examples

- EN: Encode a file:

`base64 --input={{plain_file}}`

- 中文：编码目标文件：

`base64 --input={{目标文件}}`

- EN: Decode a file:

`base64 --decode --input={{base64_file}}`

- 中文：解码目标文件：

`base64 --decode --input={{base64 编码文件}}`

- EN: Encode from `stdin`:

`echo -n "{{plain_text}}" | base64`

- 中文：通过标准输入管道进行解码：

`echo -n {{目标字符串}} | base64`

- EN: Decode from `stdin`:

`echo -n {{base64_text}} | base64 --decode`

- 中文：解码标准输入管道内容：

`echo -n {{base64 字符串}} | base64 --decode`
