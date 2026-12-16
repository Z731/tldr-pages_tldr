# eval

## English introduction

> Execute arguments as a single command in the current shell and return its result.
> More information: <https://manned.org/eval>.

## 中文介绍

> 在当前 shell 中以单个命令的形式执行参数，并返回其结果。
> 更多信息：<https://manned.org/eval>.

## Command examples

- EN: Call `echo` with the "foo" argument:

`eval "{{echo foo}}"`

- 中文：使用 'foo' 做为参数调用 `echo`：

`eval "{{echo foo}}"`

- EN: Set a variable in the current shell:

`eval "{{foo=bar}}"`

- 中文：在当前 shell 程序中设置变量：

`eval "{{foo=bar}}"`
