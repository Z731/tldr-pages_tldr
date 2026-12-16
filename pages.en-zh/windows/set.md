# set

## English introduction

> Display or set environment variables for the current instance of CMD.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/set>.

## 中文介绍

> 显示或设置当前命令行实例的环境变量。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/set>.

## Command examples

- EN: List all current environment variables:

`set`

- 中文：列出当前所有环境变量：

`set`

- EN: Set an environment variable to a specific value:

`set {{name}}={{value}}`

- 中文：为一个环境变量设置指定的值：

`set {{变量名}}={{值}}`

- EN: List environment variables starting with the specified string:

`set {{name}}`

- 中文：列出以指定字符串开头的环境变量：

`set {{变量名}}`

- EN: Prompt the user for a value for the specified variable:

`set /p {{name}}={{prompt_string}}`

- 中文：提示用户输入指定变量的值：

`set /p {{变量名}}={{提示信息}}`
