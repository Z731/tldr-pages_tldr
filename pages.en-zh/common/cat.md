# cat

## English introduction

> Print and concatenate files.
> More information: <https://www.gnu.org/software/coreutils/cat>.

## 中文介绍

> 打印和拼接文件的工具。
> 更多信息：<https://www.gnu.org/software/coreutils/cat>.

## Command examples

- EN: Print the contents of a file to the standard output:

`cat {{path/to/file}}`

- 中文：以标准输出，打印文件内容：

`cat {{file}}`

- EN: Concatenate several files into an output file:

`cat {{path/to/file1 path/to/file2 ...}} > {{path/to/output_file}}`

- 中文：多文件合并到目标文件：

`cat {{file1}} {{file2}} > {{target_file}}`

- EN: Append several files to an output file:

`cat {{path/to/file1 path/to/file2 ...}} >> {{path/to/output_file}}`

- 中文：多文件合并，并追加到目标文件：

`cat {{file1}} {{file2}} >> {{target_file}}`

- EN (no matching Chinese example): Copy the contents of a file into an output file without buffering:

`cat -u {{/dev/tty12}} > {{/dev/tty13}}`

- EN (no matching Chinese example): Write `stdin` to a file:

`cat - > {{path/to/file}}`

- 中文（无匹配英文示例）：显示行号：

`cat -n {{file}}`

- 中文（无匹配英文示例）：显示不可打印和空白的字符（使用 `M-` 前缀标记非 ASCII 字符）：

`cat -v -t -e {{file}}`
