# arithmetic

## English introduction

> Quiz on simple arithmetic problems.
> More information: <https://manpages.debian.org/bsdgames/arithmetic.6.en.html>.

## 中文介绍

> 测试见到你的算术问题。
> 更多信息：<https://manpages.debian.org/bsdgames/arithmetic.6.en.html>.

## Command examples

- EN: Start an arithmetic quiz:

`arithmetic`

- 中文：开始算术测试：

`arithmetic`

- EN: Specify one or more arithmetic [o]peration symbols to get problems on them:

`arithmetic -o {{+|-|x|/}}`

- 中文：指定一个或多个算术运算符来设计问题：

`arithmetic -o {{+|-|x|/}}`

- EN: Specify a range. Addition and multiplication problems would feature numbers between 0 and range, inclusive. Subtraction and division problems would have required result and number to be operated on, between 0 and range:

`arithmetic -r {{7}}`

- 中文：指定范围。加法和乘法问题限定 0 到指定范围之间的数字，包含上区间。减法和除法问题限制结果和运算数字必须在 0 到指定范围之间：

`arithmetic -r {{7}}`
