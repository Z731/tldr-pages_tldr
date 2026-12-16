# ag

## English

> The Silver Searcher. Like ack, but aims to be faster.
> More information: <https://github.com/ggreer/the_silver_searcher>.

- Find files containing "foo", and print the line matches in context:

`ag {{foo}}`

- Find files containing "foo" in a specific directory:

`ag {{foo}} {{path/to/directory}}`

- Find files containing "foo", but only list the filenames:

`ag -l {{foo}}`

- Find files containing "FOO" case-insensitively, and print only the match, rather than the whole line:

`ag -i -o {{FOO}}`

- Find "foo" in files with a name matching "bar":

`ag {{foo}} -G {{bar}}`

- Find files whose contents match a regular expression:

`ag '{{^ba(r|z)$}}'`

- Find files with a name matching "foo":

`ag -g {{foo}}`

## 中文

> The Silver Searcher. 类似 ack, 但是更快。
> 更多信息：<https://github.com/ggreer/the_silver_searcher>.

- 寻找内容包含"小明"的文件，并列出所在的行数：

`ag {{小明}}`

- 在指定目录中寻找内容包含 "foo" 的文件：

`ag {{小明}} {{指定的目录}}`

- 寻找内容包含 "foo" 的文件，但只列出文件名：

`ag -l {{小明}}`

- 忽略大小写，寻找内容包含 "ABC" 的文件，并只输出匹配的内容，而非整行：

`ag -i -o {{ABC}}`

- 在文件名包含"小红"的文件中寻找"小明"：

`ag {{小明}} -G {{小红}}`

- 使用正则表达式来匹配文件内容：

`ag '{{^ba(r|z)$}}'`

- 输出文件名包含"小明"的文件名：

`ag -g {{小明}}`
