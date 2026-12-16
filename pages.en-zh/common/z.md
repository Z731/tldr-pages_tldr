# z

## English

> Tracks the most used (by frecency) directories and enables quickly navigating to them using string patterns or regular expressions.
> More information: <https://github.com/rupa/z>.

- Go to a directory that contains "foo" in the name:

`z {{foo}}`

- Go to a directory that contains "foo" and then "bar":

`z {{foo}} {{bar}}`

- Go to the highest-ranked directory matching "foo":

`z -r {{foo}}`

- Go to the most recently accessed directory matching "foo":

`z -t {{foo}}`

- List all directories in `z`'s database matching "foo":

`z -l {{foo}}`

- Remove the current directory from `z`'s database:

`z -x .`

- Restrict matches to subdirectories of the current directory:

`z -c {{foo}}`

## 中文

> 记录被使用次数最多的目录并允许在它们之间以字符串或正则表达式来进行匹配和跳转。
> 更多信息：<https://github.com/rupa/z>.

- 跳转到一个名字带有 "foo" 的文件夹：

`z {{foo}}`

- 跳转到一个名字带有 "foo" 并且后面带有 "bar" 的文件夹（例：`fooesbar`）：

`z {{foo}} {{bar}}`

- 跳转到名字带有 "foo" 并且拥有最高访问次数的文件夹：

`z -r {{foo}}`

- 跳转到最近使用的名字带有 "foo" 的文件夹：

`z -t {{foo}}`

- 列出在 `z` 的数据库中名字带有 "foo" 的文件夹：

`z -l {{foo}}`

- 将当前文件夹从 `z`的数据库中移除：

`z -x .`
