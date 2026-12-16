# zsh

## English introduction

> Z SHell, a Bash-compatible command-line interpreter.
> See also: `bash`, `histexpand`.
> More information: <https://www.zsh.org>.

## 中文介绍

> Z SHell.
> 与 `bash` 和 `sh` 兼容的命令行解释器。
> 更多信息：<https://www.zsh.org>.

## Command examples

- EN: Start an interactive shell session:

`zsh`

- 中文：启动交互式解释器：

`zsh`

- EN: Execute specific [c]ommands:

`zsh -c "{{echo Hello world}}"`

- 中文：执行从参数传入的命令：

`zsh -c {{command}}`

- EN: Execute a specific script:

`zsh {{path/to/script.zsh}}`

- 中文：从文件执行命令（脚本）：

`zsh {{file}}`

- EN: Check a specific script for syntax errors without executing it:

`zsh --no-exec {{path/to/script.zsh}}`

- 中文：从文件执行命令并将执行过的命令打印到终端：

`zsh -x {{file}}`

- EN (no matching Chinese example): Execute specific commands from stdin:

`{{echo Hello world}} | zsh`

- EN (no matching Chinese example): Execute a specific script, printing each command in the script before executing it:

`zsh --xtrace {{path/to/script.zsh}}`

- EN (no matching Chinese example): Start an interactive shell session in verbose mode, printing each command before executing it:

`zsh --verbose`

- EN (no matching Chinese example): Execute a specific command inside `zsh` with disabled glob patterns:

`noglob {{command}}`
