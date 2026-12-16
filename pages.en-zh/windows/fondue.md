# fondue

## English introduction

> A command-line installer for optional Windows features.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/fondue>.

## 中文介绍

> 可选 Windows 功能的命令行安装程序。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/fondue>.

## Command examples

- EN: Enable a specific Windows feature:

`fondue /enable-feature:{{feature}}`

- 中文：启用一个指定的 Windows 功能：

`fondue /enable-feature:{{功能}}`

- EN: Hide all output messages to the user:

`fondue /enable-feature:{{feature}} /hide-ux:all`

- 中文：向用户隐藏所有输出信息：

`fondue /enable-feature:{{功能}} /hide-ux:all`

- EN: Specify a caller process name for error reporting:

`fondue /enable-feature:{{feature}} /caller-name:{{name}}`

- 中文：为错误报告指定调用者进程名称：

`fondue /enable-feature:{{功能}} /caller-name:{{名称}}`
