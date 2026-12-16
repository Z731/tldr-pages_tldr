# z

## English introduction

> Tracks the most used (by frecency) directories and enables quickly navigating to them using string patterns or regular expressions.
> More information: <https://github.com/rupa/z>.

## 中文介绍

> 记录被使用次数最多的目录并允许在它们之间以字符串或正则表达式来进行匹配和跳转。
> 更多信息：<https://github.com/rupa/z>.

## Command examples

- EN: Go to a directory that contains "foo" in the name:

`z {{foo}}`

- 中文：跳转到一个名字带有 "foo" 的文件夹：

`z {{foo}}`

- EN: Go to a directory that contains "foo" and then "bar":

`z {{foo}} {{bar}}`

- 中文：跳转到一个名字带有 "foo" 并且后面带有 "bar" 的文件夹（例：`fooesbar`）：

`z {{foo}} {{bar}}`

- EN: Go to the highest-ranked directory matching "foo":

`z -r {{foo}}`

- 中文：跳转到名字带有 "foo" 并且拥有最高访问次数的文件夹：

`z -r {{foo}}`

- EN: Go to the most recently accessed directory matching "foo":

`z -t {{foo}}`

- 中文：跳转到最近使用的名字带有 "foo" 的文件夹：

`z -t {{foo}}`

- EN: List all directories in `z`'s database matching "foo":

`z -l {{foo}}`

- 中文：列出在 `z` 的数据库中名字带有 "foo" 的文件夹：

`z -l {{foo}}`

- EN: Remove the current directory from `z`'s database:

`z -x .`

- 中文：将当前文件夹从 `z`的数据库中移除：

`z -x .`

- EN (no matching Chinese example): Restrict matches to subdirectories of the current directory:

`z -c {{foo}}`
