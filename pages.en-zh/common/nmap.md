# nmap

## English introduction

> Network exploration tool and security / port scanner.
> Some features only activate when Nmap is run with root privileges.
> More information: <https://nmap.org>.

## 中文介绍

> 网络探索工具和安全/端口扫描程序。
> 仅当以特权运行 Nmap 时，某些功能才激活。
> 更多信息：<https://nmap.org>.

## Command examples

- EN: Check if an IP address is up, and guess the remote host's operating system:

`nmap -O {{ip_or_hostname}}`

- 中文：检查 IP 地址是否可用，并猜测远程主机的操作系统：

`nmap -O {{IP 或者 主机名}}`

- EN: Try to determine whether the specified hosts are up (ping scan) and what their names are:

`nmap -sn {{ip_or_hostname}} {{optional_another_address}}`

- 中文：尝试确定指定的主机是否启动以及它们的名称是什么：

`nmap -sn {{IP 或者 主机名}} {{可选的其它地址}}`

- 中文（无匹配英文示例）：像上面一样，如果主机启动了，还可以运行默认的 1000 端口 TCP 扫描：

`nmap {{IP 或者 主机名}} {{可选的其它地址}}`

- EN: Also enable scripts, service detection, OS fingerprinting and traceroute:

`nmap -A {{address_or_addresses}}`

- 中文：也可以启用脚本，服务检测，操作系统指纹识别和跟踪路由：

`nmap -A {{一个地址 或者 多个地址}}`

- 中文（无匹配英文示例）：假设网络连接良好并加快执行速度：

`nmap -T4 {{一个地址 或者 多个地址}}`

- EN: Scan a specific list of ports (use '-p-' for all ports from 1 to 65535):

`nmap -p {{port1,port2,...,portN}} {{address_or_addresses}}`

- 中文：扫描端口的特定列表（使用 `-p` 参数覆盖所有端口，如 `-p 1-65535`，也可以明确指定几个端口，如 `-p 3306,3307,3308`）：

`nmap -p {{端口1, 端口2, ..., 端口N}} {{一个地址 或者 多个地址}}`

- 中文（无匹配英文示例）：执行 TCP 和 UDP 扫描（`-sU` 只用 UDP 扫描，`-sZ` 用 SCTP 扫描，`-sO` 用于 IP 扫描）：

`nmap -sSU {{一个地址 或者 多个地址}}`

- EN: Perform service and version detection of the top 1000 ports using default NSE scripts; writing results ('-oN') to output file:

`nmap -sC -sV -oN {{top-1000-ports.txt}} {{address_or_addresses}}`

- 中文：使用默认 NSE 脚本执行针对该主机地址的完整端口、服务、版本检测扫描，以确定弱点和信息：

`nmap -sC -sV {{一个地址 或者 多个地址}}`

- EN (no matching Chinese example): Scan target(s) carefully using 'default and safe' NSE scripts:

`nmap --script "default and safe" {{address_or_addresses}}`

- EN (no matching Chinese example): Scan web server running on standard ports 80 and 443 using all available 'http-*' NSE scripts:

`nmap --script "http-*" {{address_or_addresses}} -p 80,443`

- EN (no matching Chinese example): Perform a stealthy very slow scan ('-T0') trying to avoid detection by IDS/IPS and use decoy ('-D') source IP addresses:

`nmap -T0 -D {{decoy1_ipaddress,decoy2_ipaddress,...,decoyN_ipaddress}} {{address_or_addresses}}`
