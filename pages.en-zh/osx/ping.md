# ping

## English introduction

> Send ICMP ECHO_REQUEST packets to network hosts.
> More information: <https://ss64.com/osx/ping.html>.

## 中文介绍

> 向网络主机发送 ICMP 回显请求数据包。
> 更多信息：<https://ss64.com/osx/ping.html>.

## Command examples

- EN (no matching Chinese example): Ping the specified host:

`ping "{{hostname}}"`

- 中文（无匹配英文示例）：Ping 指定的主机：

`ping {{主机}}`

- EN: Ping a host a specific number of times:

`ping -c {{count}} "{{host}}"`

- 中文：对主机执行指定定次数的 ping 操作：

`ping -c {{次数}} {{主机}}`

- EN: Ping `host`, specifying the interval in `seconds` between requests (default is 1 second):

`ping -i {{seconds}} "{{host}}"`

- 中文：ping `主机` , 指定请求之间的间隔（以`秒`为单位）（默认为 1 秒）：

`ping -i {{秒}} {{主机}}`

- EN: Ping `host` without trying to lookup symbolic names for addresses:

`ping -n "{{host}}"`

- 中文：Ping `主机`, 但不尝试查找地址的符号名：

`ping -n {{主机}}`

- EN: Ping `host` and ring the bell when a packet is received (if your terminal supports it):

`ping -a "{{host}}"`

- 中文：ping `主机` 并在收到数据包时响铃（如果您的终端支持）：

`ping -a {{主机}}`

- EN: Ping `host` and prints the time a packet was received (this option is an Apple addition):

`ping --apple-time "{{host}}"`

- 中文：ping `主机` 并打印接收数据包的时间（此选项是 Apple 的附加项）：

`ping --apple-time {{主机}}`
