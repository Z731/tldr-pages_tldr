# units

## English

> Provide the conversion between two units of measure.
> More information: <https://www.gnu.org/software/units/>.

- Run in interactive mode:

`units`

- List all units containing a specific string in interactive mode:

`search {{string}}`

- Show the conversion between two simple units:

`units {{quarts}} {{tablespoons}}`

- Convert between units with quantities:

`units "{{15 pounds}}" {{kilograms}}`

- Show the conversion between two compound units:

`units "{{meters / second}}" "{{inches / hour}}"`

- Show the conversion between units with different dimensions:

`units "{{acres}}" "{{ft^2}}"`

- Show the conversion of byte multipliers:

`units "{{15 megabytes}}" {{bytes}}`

## 中文

> 提供两个度量单位之间的转换。
> 更多信息：<https://www.gnu.org/software/units/>.

- 以交互模式运行：

`units`

- 显示两个简单单位之间的转换：

`units {{quarts(夸脱)}} {{tablespoons(大汤匙)}}`

- 单位与数量之间的转换：

`units "{{15 pounds(磅)}}" {{kilograms(公斤)}}`

- 显示两个复合单位之间的转换：

`units "{{meters(米) / second(秒)}}" "{{inches(英尺) / hour(小时)}}"`

- 显示具有不同维度的单位之间的转换：

`units "{{acres(英亩)}}" "{{ft(英尺)^2(平方)}}"`

- 显示字节乘数的转换：

`units "{{15 megabytes(兆字节)}}" {{bytes(字节)}}`
