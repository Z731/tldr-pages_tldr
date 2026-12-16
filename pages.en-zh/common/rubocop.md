# rubocop

## English introduction

> Lint Ruby files.
> More information: <https://docs.rubocop.org/rubocop/usage/basic_usage.html>.

## 中文介绍

> 格式化 Ruby 文件。
> 更多信息：<https://docs.rubocop.org/rubocop/usage/basic_usage.html>.

## Command examples

- EN: Check all files in the current directory (including subdirectories):

`rubocop`

- 中文：检查当前目录中的所有文件（包括子目录）：

`rubocop`

- EN: Check one or more specific files or directories:

`rubocop {{path/to/file}} {{path/to/directory}}`

- 中文：检查一个或多个指定文件或目录：

`rubocop {{目录 / 文件名}} {{目录 /}}`

- EN: Write output to file:

`rubocop --out {{path/to/file}}`

- 中文：将输出写入指定文件：

`rubocop --out {{目录 / 文件名}}`

- EN: View list of cops (linter rules):

`rubocop --show-cops`

- 中文：查看规则列表（格式化规则）：

`rubocop --show-cops`

- EN: Exclude a cop:

`rubocop --except {{cop_1}} {{cop_2}}`

- 中文：排除格式规则：

`rubocop --except {{规则 1}} {{规则 2}}`

- EN: Run only specified cops:

`rubocop --only {{cop_1}} {{cop_2}}`

- 中文：只运行指定的规则：

`rubocop --only {{规则 1}} {{规则 2}}`

- EN: Auto-correct files (experimental):

`rubocop --auto-correct`

- 中文：自动更正文件（实验）：

`rubocop --auto-correct`
