# base64

## English introduction

> Encode or decode file or standard input to/from Base64, to standard output.
> More information: <https://www.gnu.org/software/coreutils/base64>.

## 中文介绍

> 将文件或标准输入编码到 Base64 或从 Base64 解码为标准输出。
> 更多信息：<https://www.gnu.org/software/coreutils/base64>.

## Command examples

- EN: Encode the contents of a file as base64 and write the result to `stdout`:

`base64 {{path/to/file}}`

- 中文：编码一个文件：

`base64 {{文件名}}`

- EN: Decode the base64 contents of a file and write the result to `stdout`:

`base64 --decode {{path/to/file}}`

- 中文：解码一个文件：

`base64 --decode {{文件名}}`

- EN: Encode from `stdin`:

`{{somecommand}} | base64`

- 中文：从标准输入编码：

`{{某指令}} | base64`

- EN: Decode from `stdin`:

`{{somecommand}} | base64 --decode`

- 中文：将标准输入解码：

`{{某指令}} | base64 --decode`
