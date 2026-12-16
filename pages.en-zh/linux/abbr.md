# abbr

## English introduction

> Manage abbreviations for the fish shell.
> User-defined words are replaced with longer phrases after they are entered.
> More information: <https://fishshell.com/docs/current/cmds/abbr.html>.

## 中文介绍

> 管理 fish shell 的缩写。
> 用户定义的词在输入后会被较长的短语替换。
> 更多信息：<https://fishshell.com/docs/current/cmds/abbr.html>.

## Command examples

- EN: Add a new abbreviation:

`abbr --add {{abbreviation_name}} {{command}} {{command_arguments}}`

- 中文：添加一个新缩写：

`abbr --add {{缩写名}} {{命令}} {{命令参数}}`

- EN: Rename an existing abbreviation:

`abbr --rename {{old_name}} {{new_name}}`

- 中文：重命名一个已有的缩写：

`abbr --rename {{旧缩写名}} {{新缩写名}}`

- EN: Erase an existing abbreviation:

`abbr --erase {{abbreviation_name}}`

- 中文：清除一个已有的缩写：

`abbr --erase {{缩写名}}`

- EN: Import the abbreviations defined on another host over SSH:

`ssh {{host_name}} abbr --show | source`

- 中文：用 SSH 导入另一台主机上定义的缩写：

`ssh {{主机名}} abbr --show | source`
