# alias

## English introduction

> Creates aliases -- words that are replaced by a command string.
> Aliases expire with the current shell session unless defined in the shell's configuration file, e.g. `~/.bashrc`.
> More information: <https://tldp.org/LDP/abs/html/aliases.html>.

## 中文介绍

> 创建别名 -- 用给定的字符串指代特定的命令。
> 别名只会在当前的 shell 会话中生效，除非它们在 shell 的配置文件中被定义，例如`~/.bashrc`.
> 更多信息：<https://tldp.org/LDP/abs/html/aliases.html>.

## Command examples

- EN (no matching Chinese example): List all aliases:

`alias`

- EN: Create a generic alias:

`alias {{word}}="{{command}}"`

- 中文：创建一个通用的别名：

`alias {{别名}}="{{命令}}"`

- EN: View the command associated to a given alias:

`alias {{word}}`

- 中文：通过给定的别名查看它所指代的命令：

`alias {{别名}}`

- EN: Remove an aliased command:

`unalias {{word}}`

- 中文：移除一个别名：

`unalias {{别名}}`

- 中文（无匹配英文示例）：列出所有的别名：

`alias -p`

- EN: Turn `rm` into an interactive command:

`alias {{rm}}="{{rm --interactive}}"`

- 中文：将 rm 转换为交互式命令：

`alias {{rm}}="{{rm -i}}"`

- EN: Create `la` as a shortcut for `ls --all`:

`alias {{la}}="{{ls --all}}"`

- 中文：创建别名 `la` 来指代 `ls -a`：

`alias {{la}}="{{ls -a}}"`
