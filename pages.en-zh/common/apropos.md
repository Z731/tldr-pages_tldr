# apropos

## English introduction

> Search the manual pages for names and descriptions.
> More information: <https://manned.org/apropos>.

## 中文介绍

> 在 manpages 中搜索，例如查找一个新命令。
> 更多信息：<https://manned.org/apropos>.

## Command examples

- EN: Search for a keyword using a regular expression:

`apropos {{regular_expression}}`

- 中文：搜索关键字：

`apropos {{正则表达式}}`

- EN: Search without restricting the output to the terminal width:

`apropos -l {{regular_expression}}`

- 中文：搜索时不限制输出到终端宽度：

`apropos -l {{正则表达式}}`

- EN (no matching Chinese example): Search for pages that contain all the expressions given:

`apropos {{regular_expression_1}} -a {{regular_expression_2}} -a {{regular_expression_3}}`
