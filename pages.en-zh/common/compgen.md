# compgen

## English introduction

> A built-in command for auto-completion in Bash, which is called on pressing TAB key twice.
> More information: <https://www.gnu.org/software/bash/manual/bash.html#index-compgen>.

## 中文介绍

> 用于在 bash 中自动完成的内置命令，按两次 tab 键即可调用该命令。
> 更多信息：<https://www.gnu.org/software/bash/manual/bash.html#index-compgen>.

## Command examples

- EN: List all commands that you could run:

`compgen -c`

- 中文：显示所有可以执行的命令：

`compgen -c`

- EN: List all aliases:

`compgen -a`

- 中文：列出所有别名：

`compgen -a`

- EN: List all functions that you could run:

`compgen -A function`

- 中文：列出所有可以运行的函数：

`compgen -A function`

- EN: Show shell reserved keywords:

`compgen -k`

- 中文：列出所有 shell 的保留关键字：

`compgen -k`

- EN: See all available commands/aliases starting with 'ls':

`compgen -ac {{ls}}`

- 中文：查看以 'ls' 开头的所有可用命令和别名：

`compgen -ac {{ls}}`
