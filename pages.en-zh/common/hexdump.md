# hexdump

## English introduction

> An ASCII, decimal, hexadecimal, octal dump.
> More information: <https://manned.org/hexdump>.

## 中文介绍

> 一个 ASCII，十进制，十六进制，八进制转换查看工具。
> 更多信息：<https://manned.org/hexdump>.

## Command examples

- EN: Print the hexadecimal representation of a file, replacing duplicate lines by '*':

`hexdump {{path/to/file}}`

- 中文：打印文件的十六进制表示形式：

`hexdump {{路径/到/文件}}`

- EN: Display the input offset in hexadecimal and its ASCII representation in two columns:

`hexdump -C {{path/to/file}}`

- 中文：以十六进制显示输入偏移量，并在最后两列中显示其 ASCII 表示形式：

`hexdump -C {{路径/到/文件}}`

- EN: Display the hexadecimal representation of a file, but interpret only n bytes of the input:

`hexdump -C -n{{number_of_bytes}} {{path/to/file}}`

- 中文：显示文件的十六进制表示，但只解释输入的 N 个字节：

`hexdump -C -n{{字节数}} {{路径/到/文件}}`

- EN (no matching Chinese example): Don't replace duplicate lines with '*':

`hexdump --no-squeezing {{path/to/file}}`
