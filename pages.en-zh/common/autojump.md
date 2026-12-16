# autojump

## English

> Quickly jump among the directories you visit the most.
> Aliases like j or jc are provided for even less typing.
> More information: <https://github.com/wting/autojump>.

- Jump to a directory that contains the given pattern:

`j {{pattern}}`

- Jump to a sub-directory (child) of the current directory that contains the given pattern:

`jc {{pattern}}`

- Open a directory that contains the given pattern in the operating system file manager:

`jo {{pattern}}`

- Remove non-existing directories from the autojump database:

`j --purge`

- Show the entries in the autojump database:

`j -s`

## 中文

> 快速跳转，访问次数最多的文件夹优先。
> 使用 `j`、`jc`、和 `jo` 作为别名。
> 更多信息：<https://github.com/wting/autojump>.

- 跳转到包含指定通配符的目录：

`j {{通配符表达式}}`

- 跳转到包含指定通配符的目录的下一级：

`jc {{通配符表达式}}`

- 使用系统文件管理器，打开指定的目录：

`jo {{通配符表达式}}`

- 从 autojump 数据库中删除不存在的目录：

`j --purge`

- 展示 autojump 数据库数据：

`j -s`
