# findstr

## English introduction

> Find specified text within one or more files.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/findstr>.

## 中文介绍

> 在一个或多个文件中查找指定的文本。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/findstr>.

## Command examples

- EN: Find space-separated string(s) in all files:

`findstr "{{query}}" *`

- 中文：在所有文件中查找以空格分隔的字符串：

`findstr "{{查询语句 查询语句 ..}}" *`

- EN (no matching Chinese example): Find space-separated string(s) in a piped command's output:

`{{dir}} | findstr "{{query}}"`

- EN: Find space-separated string(s) in all files recur[s]ively:

`findstr /s "{{query}}" *`

- 中文：以递归方式在所有文件中查找以空格分隔的字符串：

`findstr /s "{{查询语句 查询语句 ..}}" *`

- EN: Find strings using a case-insensitive search:

`findstr /i "{{query}}" *"`

- 中文：查找时不区分大小写：

`findstr /i "{{查询语句}}" *"`

- EN: Find strings in all files using regular expressions:

`findstr /r "{{expression}}" *`

- 中文：使用正则表达式搜索：

`findstr /r "{{正则表达式}}" *`

- EN: Find a literal string (containing spaces) in all text files:

`findstr /c:"{{query}}" *.txt`

- 中文：在所有文本文件中查找文字字符串（包含空格）：

`findstr /c:"{{查询语句}}" *.txt`

- 中文（无匹配英文示例）：只查找完全匹配的行：

`findstr /x "{{查询语句}}" *`

- EN: Display the line number before each matching line:

`findstr /n "{{query}}" *`

- 中文：显示匹配的行的行数：

`findstr /n "{{查询语句}}" *`

- EN: Display only the filenames that contain a match:

`findstr /m "{{query}}" *`

- 中文：只显示匹配的文件名：

`findstr /m "{{查询语句}}" *`
