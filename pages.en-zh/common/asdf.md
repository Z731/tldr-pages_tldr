# asdf

## English introduction

> Command-line interface for managing versions of different packages.
> More information: <https://asdf-vm.com>.

## 中文介绍

> 可扩展的包版本管理器，支持 Nodejs、Ruby、Elixir 和 Erlang 等。
> 更多信息：<https://asdf-vm.com>.

## Command examples

- EN (no matching Chinese example): List all available plugins:

`asdf plugin list all`

- EN (no matching Chinese example): Install a plugin:

`asdf plugin add {{name}}`

- EN (no matching Chinese example): List all available versions for a package:

`asdf list all {{name}}`

- 中文（无匹配英文示例）：可用插件清单：

`asdf plugin-list-all`

- 中文（无匹配英文示例）：安装插件：

`asdf plugin-add {{插件名}}`

- 中文（无匹配英文示例）：软件包的可用版本清单：

`asdf list-all {{软件包名}}`

- EN: Install a specific version of a package:

`asdf install {{name}} {{version}}`

- 中文：安装指定版本的软件包：

`asdf install {{软件包名}} {{版本}}`

- EN: Set global version for a package:

`asdf global {{name}} {{version}}`

- 中文：设置软件包的全局安装版本：

`asdf global {{软件包名}} {{版本}}`

- EN: Set local version for a package:

`asdf local {{name}} {{version}}`

- 中文：设置软件包的本地版本：

`asdf local {{软件包名}} {{版本}}`
