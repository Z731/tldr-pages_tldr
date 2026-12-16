# go doc

## English introduction

> Show documentation for a package or symbol.
> More information: <https://golang.org/cmd/go/#hdr-Show_documentation_for_package_or_symbol>.

## 中文介绍

> 显示包或符号的文档。
> 更多信息：<https://golang.org/cmd/go/#hdr-Show_documentation_for_package_or_symbol>.

## Command examples

- EN: Show documentation for the current package:

`go doc`

- 中文：显示当前包的文档：

`go doc`

- EN: Show package documentation and exported symbols:

`go doc {{encoding/json}}`

- 中文：显示包文档及导出符号：

`go doc {{encoding/json}}`

- EN: Show also documentation of symbols:

`go doc -all {{encoding/json}}`

- 中文：同时显示符号的文档：

`go doc -all {{encoding/json}}`

- EN: Show also sources:

`go doc -all -src {{encoding/json}}`

- 中文：同时显示源代码：

`go doc -all -src {{encoding/json}}`

- EN: Show a specific symbol:

`go doc -all -src {{encoding/json.Number}}`

- 中文：显示指定的符号：

`go doc -all -src {{encoding/json.Number}}`
