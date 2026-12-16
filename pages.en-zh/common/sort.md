# sort

## English introduction

> Sort lines of text files.
> More information: <https://www.gnu.org/software/coreutils/sort>.

## 中文介绍

> 对文本文件的行进行排序。
> 更多信息：<https://www.gnu.org/software/coreutils/sort>.

## Command examples

- EN: Sort a file in ascending order:

`sort {{path/to/file}}`

- 中文：以升序对文件进行排序：

`sort {{路径/到/文件}}`

- EN: Sort a file in descending order:

`sort --reverse {{path/to/file}}`

- 中文：以降序对文件进行排序：

`sort --reverse {{路径/到/文件}}`

- EN: Sort a file in case-insensitive way:

`sort --ignore-case {{path/to/file}}`

- 中文：以不区分大小写的方式对文件进行排序：

`sort --ignore-case {{路径/到/文件}}`

- EN (no matching Chinese example): Sort a file using numeric rather than alphabetic order:

`sort --numeric-sort {{path/to/file}}`

- 中文（无匹配英文示例）：用数字而不是字母顺序对文件进行排序：

`sort --numeric-sort={{路径/到/文件}}`

- EN: Sort `/etc/passwd` by the 3rd field of each line numerically, using ":" as a field separator:

`sort --field-separator={{:}} --key={{3n}} {{/etc/passwd}}`

- 中文：按每行的第 3 个字段对 `/etc/passwd` 进行数字排序，使用 “:” 作为字段分隔符：

`sort --field-separator={{:}} --key={{3n}} {{/etc/passwd}}`

- EN: Sort a file preserving only unique lines:

`sort --unique {{path/to/file}}`

- 中文：对一个文件进行排序，只保留唯一的行：

`sort --unique {{路径/到/文件}}`

- EN: Sort a file, printing the output to the specified output file (can be used to sort a file in-place):

`sort --output={{path/to/file}} {{path/to/file}}`

- 中文：对一个文件进行排序，将输出结果打印到指定的输出文件中（可以用来对一个文件进行原地排序）：

`sort --output={{路径/到/文件}} {{路径/到/文件}}`

- EN: Sort numbers with exponents:

`sort --general-numeric-sort {{path/to/file}}`

- 中文：对带有指数的数字进行排序：

`sort --general-numeric-sort {{路径/到/文件}}`
