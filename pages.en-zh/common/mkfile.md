# mkfile

## English introduction

> Create one or more empty files of any size.
> More information: <https://manned.org/mkfile>.

## 中文介绍

> 创建一个或多个任意大小的空文件。
> 更多信息：<https://manned.org/mkfile>.

## Command examples

- EN: Create an empty file of 15 kilobytes:

`mkfile -n {{15k}} {{path/to/file}}`

- 中文：创建一个 15 千字节的空文件：

`mkfile -n {{15k}} {{文件名}}`

- EN: Create a file of a given size and unit (bytes, KB, MB, GB):

`mkfile -n {{size}}{{b|k|m|g}} {{path/to/file}}`

- 中文：创建给定大小和单位的文件（bytes, KB, MB, GB）：

`mkfile -n {{大小}}{{b|k|m|g}} {{文件名}}`

- EN: Create two files of 4 megabytes each:

`mkfile -n {{4m}} {{first_filename}} {{second_filename}}`

- 中文：创建两个 4 兆字节的文件：

`mkfile -n {{4m}} {{文件名 1}} {{文件名 2}}`
