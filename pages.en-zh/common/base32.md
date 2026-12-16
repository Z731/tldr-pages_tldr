# base32

## English

> Encode or decode file or standard input to/from Base32, to standard output.
> More information: <https://www.gnu.org/software/coreutils/base32>.

- Encode a file:

`base32 {{path/to/file}}`

- Decode a file:

`base32 --decode {{path/to/file}}`

- Encode from `stdin`:

`{{somecommand}} | base32`

- Decode from `stdin`:

`{{somecommand}} | base32 --decode`

## 中文

> 将文件或标准输入编码到 Base32 或从 Base32 解码为标准输出。
> 更多信息：<https://www.gnu.org/software/coreutils/base32>.

- 编码一个文件：

`base32 {{文件名}}`

- 解码一个文件：

`base32 --decode {{文件名}}`

- 从标准输入编码：

`{{某指令}} | base32`

- 将标准输入解码：

`{{某指令}} | base32 --decode`
