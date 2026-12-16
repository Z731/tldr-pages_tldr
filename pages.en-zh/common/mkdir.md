# mkdir

## English

> Create directories and set their permissions.
> More information: <https://www.gnu.org/software/coreutils/mkdir>.

- Create specific directories:

`mkdir {{path/to/directory1 path/to/directory2 ...}}`

- Create specific directories and their [p]arents if needed:

`mkdir -p {{path/to/directory1 path/to/directory2 ...}}`

- Create directories with specific permissions:

`mkdir -m {{rwxrw-r--}} {{path/to/directory1 path/to/directory2 ...}}`

## 中文

> 创建目录。
> 更多信息：<https://www.gnu.org/software/coreutils/mkdir>.

- 在当前目录或给定路径下创建一个目录：

`mkdir {{目录}}`

- 在当前目录下创建多个目录：

`mkdir {{目录_1 目录_2 ...}}`

- 递归地创建目录（对创建嵌套目录很有用）：

`mkdir -p {{路径/到/目录}}`
