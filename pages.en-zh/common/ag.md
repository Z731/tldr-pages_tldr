# ag

## English introduction

> The Silver Searcher. Like ack, but aims to be faster.
> More information: <https://github.com/ggreer/the_silver_searcher>.

## 中文介绍

> The Silver Searcher. 类似 ack, 但是更快。
> 更多信息：<https://github.com/ggreer/the_silver_searcher>.

## Command examples

- EN: Find files containing "foo", and print the line matches in context:

`ag {{foo}}`

- 中文：寻找内容包含"小明"的文件，并列出所在的行数：

`ag {{小明}}`

- EN: Find files containing "foo" in a specific directory:

`ag {{foo}} {{path/to/directory}}`

- 中文：在指定目录中寻找内容包含 "foo" 的文件：

`ag {{小明}} {{指定的目录}}`

- EN: Find files containing "foo", but only list the filenames:

`ag -l {{foo}}`

- 中文：寻找内容包含 "foo" 的文件，但只列出文件名：

`ag -l {{小明}}`

- EN: Find files containing "FOO" case-insensitively, and print only the match, rather than the whole line:

`ag -i -o {{FOO}}`

- 中文：忽略大小写，寻找内容包含 "ABC" 的文件，并只输出匹配的内容，而非整行：

`ag -i -o {{ABC}}`

- EN: Find "foo" in files with a name matching "bar":

`ag {{foo}} -G {{bar}}`

- 中文：在文件名包含"小红"的文件中寻找"小明"：

`ag {{小明}} -G {{小红}}`

- EN: Find files whose contents match a regular expression:

`ag '{{^ba(r|z)$}}'`

- 中文：使用正则表达式来匹配文件内容：

`ag '{{^ba(r|z)$}}'`

- EN: Find files with a name matching "foo":

`ag -g {{foo}}`

- 中文：输出文件名包含"小明"的文件名：

`ag -g {{小明}}`
