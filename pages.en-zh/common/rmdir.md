# rmdir

## English introduction

> Remove directories without files.
> See also: `rm`.
> More information: <https://www.gnu.org/software/coreutils/rmdir>.

## 中文介绍

> 删除一个目录。
> 更多信息：<https://www.gnu.org/software/coreutils/rmdir>.

## Command examples

- EN: Remove specific directories:

`rmdir {{path/to/directory1 path/to/directory2 ...}}`

- 中文：删除空目录，使用 `rm -r` 删除非空目录：

`rmdir {{路径/到/目录}}`

- EN: Remove specific nested directories recursively:

`rmdir -p {{path/to/directory1 path/to/directory2 ...}}`

- 中文：删除目标及其父目录（对嵌套的目录有用）：

`rmdir -p {{路径/到/目录}}`
