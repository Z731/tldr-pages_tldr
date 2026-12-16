# mdfind

## English

> List files matching a given query.
> More information: <https://ss64.com/osx/mdfind.html>.

- Find a file by its name:

`mdfind -name {{file}}`

- Find a file by its content:

`mdfind "{{query}}"`

- Find a file containing a string, in a given directory:

`mdfind -onlyin {{directory}} "{{query}}"`

## 中文

> 列出与给定查询匹配的文件。
> 更多信息：<https://ss64.com/osx/mdfind.html>.

- 按文件名查找文件：

`mdfind -name {{文件}}`

- 按内容查找文件：

`mdfind {{查找的字符串}}`

- 在给定目录中查找包含字符串的文件：

`mdfind -onlyin {{目录}} {{字符串}}`
