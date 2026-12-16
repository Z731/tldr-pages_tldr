# yank

## English introduction

> Read input from `stdin` and display a selection interface that allows a field to be selected and copied to the clipboard.
> More information: <https://manned.org/yank>.

## 中文介绍

> 从 stdin 读取输入并显示一个选择界面，该界面允许选择一个字段并将其复制到剪贴板。
> 更多信息：<https://manned.org/yank>.

## Command examples

- EN: Yank using the default delimiters (\f, \n, \r, \s, \t):

`{{sudo dmesg}} | yank`

- 中文：使用默认分隔符（\f, \n, \r, \s, \t）：

`{{sudo dmesg}} | yank`

- EN: Yank an entire line:

`{{sudo dmesg}} | yank -l`

- 中文：输入单行：

`{{sudo dmesg}} | yank -l`

- EN: Yank using a specific delimiter:

`{{echo hello=world}} | yank -d {{=}}`

- 中文：使用特定分 `=` 隔符输入：

`{{echo hello=world}} | yank -d {{=}}`

- EN: Only yank fields matching a specific pattern:

`{{ps ux}} | yank -g "{{[0-9]+}}"`

- 中文：只有与特定正则表达式匹配的内容才输入：

`{{ps ux}} | yank -g "{{[0-9]+}}"`
