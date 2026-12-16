# cmd

## English introduction

> The Windows command interpreter.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/cmd>.

## 中文介绍

> Windows 命令解释器。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/cmd>.

## Command examples

- EN: Start an interactive shell session:

`cmd`

- 中文：开启一个新的命令行实例：

`cmd`

- EN: Execute a [c]ommand:

`cmd /c "{{command}}"`

- 中文：运行指定的命令然后退出：

`cmd /c "{{命令}}"`

- EN (no matching Chinese example): Execute a script:

`cmd {{path/to/file.bat}}`

- EN: Execute a command and then enter an interactive shell:

`cmd /k "{{command}}"`

- 中文：执行一个指定的命令，之后进入一个交互式 shell：

`cmd /k "{{命令}}"`

- EN: Start an interactive shell session where `echo` is disabled in command output:

`cmd /q`

- 中文：不显示命令的输出结果：

`cmd /q`

- 中文（无匹配英文示例）：启用或禁用命令扩展：

`cmd /e:{{on|off}}`

- 中文（无匹配英文示例）：启用或禁用文件和目录名的自动补全：

`cmd /f:{{on|off}}`

- EN: Start an interactive shell session with delayed [v]ariable expansion enabled or disabled:

`cmd /v:{{on|off}}`

- 中文：启用或禁用环境变量扩展：

`cmd /v:{{on|off}}`

- EN (no matching Chinese example): Start an interactive shell session with command [e]xtensions enabled or disabled:

`cmd /e:{{on|off}}`

- EN: Start an interactive shell session with used Unicode encoding:

`cmd /u`

- 中文：强制输出内容使用 Unicode 编码：

`cmd /u`
