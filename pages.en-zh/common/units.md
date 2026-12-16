# units

## English introduction

> Provide the conversion between two units of measure.
> More information: <https://www.gnu.org/software/units/>.

## 中文介绍

> 提供两个度量单位之间的转换。
> 更多信息：<https://www.gnu.org/software/units/>.

## Command examples

- EN: Run in interactive mode:

`units`

- 中文：以交互模式运行：

`units`

- EN (no matching Chinese example): List all units containing a specific string in interactive mode:

`search {{string}}`

- EN: Show the conversion between two simple units:

`units {{quarts}} {{tablespoons}}`

- 中文：显示两个简单单位之间的转换：

`units {{quarts(夸脱)}} {{tablespoons(大汤匙)}}`

- EN: Convert between units with quantities:

`units "{{15 pounds}}" {{kilograms}}`

- 中文：单位与数量之间的转换：

`units "{{15 pounds(磅)}}" {{kilograms(公斤)}}`

- EN: Show the conversion between two compound units:

`units "{{meters / second}}" "{{inches / hour}}"`

- 中文：显示两个复合单位之间的转换：

`units "{{meters(米) / second(秒)}}" "{{inches(英尺) / hour(小时)}}"`

- EN: Show the conversion between units with different dimensions:

`units "{{acres}}" "{{ft^2}}"`

- 中文：显示具有不同维度的单位之间的转换：

`units "{{acres(英亩)}}" "{{ft(英尺)^2(平方)}}"`

- EN: Show the conversion of byte multipliers:

`units "{{15 megabytes}}" {{bytes}}`

- 中文：显示字节乘数的转换：

`units "{{15 megabytes(兆字节)}}" {{bytes(字节)}}`
