# mdfind

## English introduction

> List files matching a given query.
> More information: <https://ss64.com/osx/mdfind.html>.

## 中文介绍

> 列出与给定查询匹配的文件。
> 更多信息：<https://ss64.com/osx/mdfind.html>.

## Command examples

- EN: Find a file by its name:

`mdfind -name {{file}}`

- 中文：按文件名查找文件：

`mdfind -name {{文件}}`

- EN (no matching Chinese example): Find a file by its content:

`mdfind "{{query}}"`

- 中文（无匹配英文示例）：按内容查找文件：

`mdfind {{查找的字符串}}`

- EN: Find a file containing a string, in a given directory:

`mdfind -onlyin {{directory}} "{{query}}"`

- 中文：在给定目录中查找包含字符串的文件：

`mdfind -onlyin {{目录}} {{字符串}}`
