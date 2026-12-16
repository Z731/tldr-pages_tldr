# split

## English introduction

> Split a file into pieces.
> More information: <https://ss64.com/osx/split.html>.

## 中文介绍

> 把一个文件拆分成几块。
> 更多信息：<https://ss64.com/osx/split.html>.

## Command examples

- EN: Split a file, each split having 10 lines (except the last split):

`split -l {{10}} {{filename}}`

- 中文：分割一个文件，每个分割部分有 10 行（除了最后一个）：

`split -l {{10}} {{文件名}}`

- EN: Split a file by a regular expression. The matching line will be the first line of the next output file:

`split -p {{cat|^[dh]og}} {{filename}}`

- 中文：用正则表达式拆分文件。匹配行将是下一个输出文件的第一行：

`split -p {{cat|^[dh]og}} {{文件名}}`

- EN: Split a file with 512 bytes in each split (except the last split; use 512k for kilobytes and 512m for megabytes):

`split -b {{512}} {{filename}}`

- 中文：拆分一个文件，每个拆分中有 512 个字节（除了最后一个文件，使用 512K 表示 Kb，512M 表示 Mb）：

`split -b {{512}} {{文件名}}`
