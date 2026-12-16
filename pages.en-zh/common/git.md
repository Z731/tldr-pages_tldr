# git

## English introduction

> Distributed version control system.
> Some subcommands such as `commit`, `add`, `branch`, `checkout`, `push`, etc. have their own usage documentation, accessible via `tldr git subcommand`.
> More information: <https://git-scm.com/>.

## 中文介绍

> 分布式版本控制系统。
> 类似如 `commit`、`add`、`branch`、`checkout`、`push` 等子命令都有自己的使用文档，可以通过 `tldr git {{子命令}}` 的形式查阅。
> 更多信息：<https://git-scm.com/>.

## Command examples

- EN: Check the Git version:

`git --version`

- 中文：检查 git 的版本号：

`git --version`

- EN: Show general help:

`git --help`

- 中文：显示帮助文档：

`git --help`

- EN: Show help on a Git subcommand (like `clone`, `add`, `push`, `log`, etc.):

`git help {{subcommand}}`

- 中文：显示 git 子命令的详细帮助文档（如 `clone`, `add`, `push`, `log` 等子命令）：

`git help {{子命令}}`

- EN: Execute a Git subcommand:

`git {{subcommand}}`

- 中文：执行 git 的子命令：

`git {{子命令}}`

- EN: Execute a Git subcommand on a custom repository root path:

`git -C {{path/to/repo}} {{subcommand}}`

- 中文：在自定义的 git 仓库根路径下执行子命令：

`git -C {{仓库地址}} {{子命令}}`

- EN: Execute a Git subcommand with a given configuration set:

`git -c '{{config.key}}={{value}}' {{subcommand}}`

- 中文：在给定参数条件下，执行 git 的子命令：

`git -c '{{配置项}}={{值}}' {{子命令}}`
