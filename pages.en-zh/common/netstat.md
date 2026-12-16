# netstat

## English introduction

> Displays network-related information such as open connections, open socket ports, etc.
> More information: <https://man7.org/linux/man-pages/man8/netstat.8.html>.

## 中文介绍

> 显示与网络相关的信息，如打开的连接、打开的套接字端口等。
> 更多信息：<https://man7.org/linux/man-pages/man8/netstat.8.html>.

## Command examples

- EN (no matching Chinese example): List all ports:

`netstat --all`

- EN (no matching Chinese example): List all listening ports:

`netstat --listening`

- EN (no matching Chinese example): List listening TCP ports:

`netstat --tcp`

- EN (no matching Chinese example): Display PID and program names:

`netstat --program`

- EN (no matching Chinese example): List information continuously:

`netstat --continuous`

- EN (no matching Chinese example): List routes and do not resolve IP addresses to hostnames:

`netstat --route --numeric`

- EN (no matching Chinese example): List listening TCP and UDP ports (+ user and process if you're root):

`netstat --listening --program --numeric --tcp --udp --extend`

- 中文（无匹配英文示例）：列出所有端口：

`netstat -a`

- 中文（无匹配英文示例）：列出所有被侦听端口：

`netstat -l`

- 中文（无匹配英文示例）：列出侦听的 TCP 端口：

`netstat -t`

- 中文（无匹配英文示例）：显示监听给定协议监听的 PID 和程序名：

`netstat -p {{协议}}`

- 中文（无匹配英文示例）：打印路由表：

`netstat -nr`
