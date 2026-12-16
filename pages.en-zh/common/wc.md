# wc

## English

> Count lines, words, and bytes.
> More information: <https://www.gnu.org/software/coreutils/wc>.

- Count all lines in a file:

`wc --lines {{path/to/file}}`

- Count all words in a file:

`wc --words {{path/to/file}}`

- Count all bytes in a file:

`wc --bytes {{path/to/file}}`

- Count all characters in a file (taking multi-byte characters into account):

`wc --chars {{path/to/file}}`

- Count all lines, words and bytes from `stdin`:

`{{find .}} | wc`

- Count the length of the longest line in number of characters:

`wc --max-line-length {{path/to/file}}`

## 中文

> 计数行、单词或字节。
> 更多信息：<https://www.gnu.org/software/coreutils/wc>.

- 计数文件中的行数：

`wc -l {{文件}}`

- 计数文件中的单词数：

`wc -w {{文件}}`

- 计数文件中的字符（字节）：

`wc -c {{文件}}`

- 计数文件中的字符数（考虑所有多字节的字符）：

`wc -m {{文件}}`

- 使用标准输入，按顺序计数行、单词和字符（字节）：

`{{find .}} | wc`
