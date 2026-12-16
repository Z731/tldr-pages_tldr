# tldr

## English introduction

> Display simple help pages for command-line tools from the tldr-pages project.
> More information: <https://tldr.sh>.

## 中文介绍

> 简化过的 man 帮助手册。
> 更多信息：<https://tldr.sh>.

## Command examples

- EN: Print the tldr page for a specific command (hint: this is how you got here!):

`tldr {{command}}`

- 中文：获取一个命令的用例（提示：这就是你怎么得到本信息的）：

`tldr {{command}}`

- EN (no matching Chinese example): Print the tldr page for a specific subcommand:

`tldr {{command}}-{{subcommand}}`

- EN: Print the tldr page for a command for a specific [p]latform:

`tldr -p {{android|linux|osx|sunos|windows}} {{command}}`

- 中文：展示 Linux 下 tar 的 tldr 文档：

`tldr -p {{linux}} {{tar}}`

- 中文（无匹配英文示例）：获取一个 Git 子命令的帮助：

`tldr {{git checkout}}`

- EN: [u]pdate the local cache of tldr pages:

`tldr -u`

- 中文：更新本地页面（如果客户端支持缓存）：

`tldr -u`
