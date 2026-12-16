# apropos

## English

> Search the manual pages for names and descriptions.
> More information: <https://manned.org/apropos>.

- Search for a keyword using a regular expression:

`apropos {{regular_expression}}`

- Search without restricting the output to the terminal width:

`apropos -l {{regular_expression}}`

- Search for pages that contain all the expressions given:

`apropos {{regular_expression_1}} -a {{regular_expression_2}} -a {{regular_expression_3}}`

## 中文

> 在 manpages 中搜索，例如查找一个新命令。
> 更多信息：<https://manned.org/apropos>.

- 搜索关键字：

`apropos {{正则表达式}}`

- 搜索时不限制输出到终端宽度：

`apropos -l {{正则表达式}}`
