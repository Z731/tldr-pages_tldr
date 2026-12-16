# locate

## English introduction

> Find filenames quickly.
> More information: <https://manned.org/locate>.

## 中文介绍

> 快速查找文件名。
> 更多信息：<https://manned.org/locate>.

## Command examples

- EN (no matching Chinese example): Look for pattern in the database. Note: the database is recomputed periodically (usually weekly or daily):

`locate "{{pattern}}"`

- 中文（无匹配英文示例）：在数据库中查找关键字。注意：数据库定期重新更新（通常每周或每天）：

`locate {{关键字}}`

- EN: Look for a file by its exact filename (a pattern containing no globbing characters is interpreted as `*pattern*`):

`locate */{{filename}}`

- 中文：按文件名查找文件（不包含填充字符的模式被解释为 `*关键字*`）：

`locate */{{文件名}}`

- EN: Recompute the database. You need to do it if you want to find recently added files:

`sudo /usr/libexec/locate.updatedb`

- 中文：重新建立文件数据索引数据库。如果要查找最近添加的文件，则需要执行此操作：

`sudo /usr/libexec/locate.updatedb`
