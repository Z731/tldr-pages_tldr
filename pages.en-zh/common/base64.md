# base64

## English

> Encode or decode file or standard input to/from Base64, to standard output.
> More information: <https://www.gnu.org/software/coreutils/base64>.

- Encode the contents of a file as base64 and write the result to `stdout`:

`base64 {{path/to/file}}`

- Decode the base64 contents of a file and write the result to `stdout`:

`base64 --decode {{path/to/file}}`

- Encode from `stdin`:

`{{somecommand}} | base64`

- Decode from `stdin`:

`{{somecommand}} | base64 --decode`

## 中文

> 将文件或标准输入编码到 Base64 或从 Base64 解码为标准输出。
> 更多信息：<https://www.gnu.org/software/coreutils/base64>.

- 编码一个文件：

`base64 {{文件名}}`

- 解码一个文件：

`base64 --decode {{文件名}}`

- 从标准输入编码：

`{{某指令}} | base64`

- 将标准输入解码：

`{{某指令}} | base64 --decode`
