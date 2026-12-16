# bmon

## English introduction

> Monitor bandwidth and capture network related statistics.
> More information: <https://github.com/tgraf/bmon>.

## 中文介绍

> 监控带宽并捕获网络相关统计信息。
> 更多信息：<https://github.com/tgraf/bmon>.

## Command examples

- EN: Display the list of all the interfaces:

`bmon -a`

- 中文：显示所有接口的列表：

`bmon -a`

- EN: Display data transfer rates in bits per second:

`bmon -b`

- 中文：以每秒位数显示数据传输速率：

`bmon -b`

- EN: Set policy to define which network interface(s) is/are displayed:

`bmon -p {{interface_1,interface_2,interface_3}}`

- 中文：设置策略以定义显示哪些网络接口：

`bmon -p {{interface_1,interface_2,interface_3}}`

- EN: Set interval (in seconds) in which rate per counter is calculated:

`bmon -R {{2.0}}`

- 中文：设置计算每个计数器速率的间隔（以秒为单位）：

`bmon -R {{2.0}}`
