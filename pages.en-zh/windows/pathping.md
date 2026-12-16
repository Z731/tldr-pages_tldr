# pathping

## English introduction

> A trace route tool combining features of `ping` and `tracert`.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/pathping>.

## 中文介绍

> 一种结合了`ping`和`tracert`功能的跟踪路由工具。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/pathping>.

## Command examples

- EN: Ping and trace the route to a host:

`pathping {{hostname}}`

- 中文：Ping 并追踪主机的路由：

`pathping {{主机名}}`

- EN: Do not perform reverse lookup of IP address to hostname:

`pathping {{hostname}} -n`

- 中文：不要对主机名执行 IP 地址的反向查找：

`pathping {{主机名}} -n`

- EN: Specify the maximum number of hops to search for the target (the default is 30):

`pathping {{hostname}} -h {{max_hops}}`

- 中文：指定要搜索目标的最大跃点数（默认值为 30）：

`pathping {{主机名}} -h {{最大跃点数}}`

- EN: Specify the milliseconds to wait between pings (the default is 240):

`pathping {{hostname}} -p {{time}}`

- 中文：指定 ping 之间等待的毫秒数（默认值为 240）：

`pathping {{主机名}} -p {{时间}}`

- EN: Specify the number of queries per hop (the default is 100):

`pathping {{hostname}} -q {{queries}}`

- 中文：指定每跳的查询数（默认值为 100）：

`pathping {{主机名}} -q {{查询语句}}`

- EN: Force IPV4 usage:

`pathping {{hostname}} -4`

- 中文：强制使用 IPV4：

`pathping {{主机名}} -4`

- EN: Force IPV6 usage:

`pathping {{hostname}} -6`

- 中文：强制使用 IPV6：

`pathping {{主机名}} -6`

- EN: Display detailed usage information:

`pathping /?`

- 中文：显示详细的使用帮助：

`pathping /?`
