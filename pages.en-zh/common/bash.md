# bash

## English introduction

> Bourne-Again SHell, an `sh`-compatible command-line interpreter.
> See also: `zsh`, `histexpand` (history expansion).
> More information: <https://gnu.org/software/bash/>.

## 中文介绍

> Bourne-Again SHell.
> 兼容`sh`的命令行解释器。
> 更多信息：<https://gnu.org/software/bash/>.

## Command examples

- EN: Start an interactive shell session:

`bash`

- 中文：启动交互式 shell：

`bash`

- EN (no matching Chinese example): Start an interactive shell session without loading startup configs:

`bash --norc`

- EN: Execute specific [c]ommands:

`bash -c "{{echo 'bash is executed'}}"`

- 中文：执行命令：

`bash -c "{{command}}"`

- EN: Execute a specific script:

`bash {{path/to/script.sh}}`

- 中文：执行脚本文件：

`bash {{file.sh}}`

- EN: Execute a specific script while printing each command before executing it:

`bash -x {{path/to/script.sh}}`

- 中文：执行脚本文件，并将所有执行过的命令输出到终端：

`bash -x {{file.sh}}`

- EN: Execute a specific script and stop at the first [e]rror:

`bash -e {{path/to/script.sh}}`

- 中文：执行脚本文件，并在第一个错误处终止：

`bash -e {{file.sh}}`

- EN (no matching Chinese example): Execute specific commands from `stdin`:

`{{echo "echo 'bash is executed'"}} | bash`

- 中文（无匹配英文示例）：从输入（stdin）读取命令：

`bash -s`

- 中文（无匹配英文示例）：将跟随的所有选项原样传递到要执行的脚本文件（可与`-s`选项共用来将选项传递到来自输入的命令 / 脚本）：

`bash --`

- 中文（无匹配英文示例）：打印 bash 的版本信息（使用`echo $BASH_VERSION`来获得纯粹的版本字符串）：

`bash --version`
