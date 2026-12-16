# doskey

## English introduction

> Manage macros, windows commands and command-lines.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/doskey>.

## 中文介绍

> 管理宏，Windows 命令和命令行。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/doskey>.

## Command examples

- EN: List available macros:

`doskey /macros`

- 中文：列出可用的宏：

`doskey /macros`

- EN: Create a new macro:

`doskey {{name}} = "{{command}}"`

- 中文：创建一个新的宏：

`doskey {{宏的名称}} = "{{命令}}"`

- EN: Create a new macro for a specific executable:

`doskey /exename={{executable}} {{name}} = "{{command}}"`

- 中文：为指定可执行文件创建新的宏：

`doskey /exename={{可执行文件名}} {{宏的名称}} = "{{命令}}"`

- EN: Remove a macro:

`doskey {{name}} =`

- 中文：删除一个宏：

`doskey {{宏的名称}} =`

- EN: Display all commands that are stored in memory:

`doskey /history`

- 中文：列出所有储存在内存中的命令：

`doskey /history`

- EN: Save macros to a file for portability:

`doskey /macros > {{macinit}}`

- 中文：将宏保存到文件以便于移植：

`doskey /macros > {{保存宏的文件名}}`

- EN: Load macros from a file:

`doskey /macrofile = {{macinit}}`

- 中文：从文件中加载宏：

`doskey /macrofile = {{保存宏的文件名}}`
