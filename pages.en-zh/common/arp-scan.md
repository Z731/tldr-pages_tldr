# arp-scan

## English introduction

> Send ARP packets to hosts (specified as IP addresses or hostnames) to scan the local network.
> More information: <https://github.com/royhills/arp-scan>.

## 中文介绍

> 发送 ARP 数据包到特定主机（指定 IP 地址或主机名），来扫描本地网络。
> 更多信息：<https://github.com/royhills/arp-scan>.

## Command examples

- EN: Scan the current local network:

`arp-scan --localnet`

- 中文：扫描当前本地网络：

`arp-scan --localnet`

- EN: Scan an IP network with a custom bitmask:

`arp-scan {{192.168.1.1}}/{{24}}`

- 中文：扫描带有自定义位掩码的 IP 网络：

`arp-scan {{192.168.1.1}}/{{24}}`

- EN: Scan an IP network within a custom range:

`arp-scan {{127.0.0.0}}-{{127.0.0.31}}`

- 中文：扫描自定义范围内的 IP 网络：

`arp-scan {{127.0.0.0}}-{{127.0.0.31}}`

- EN: Scan an IP network with a custom net mask:

`arp-scan {{10.0.0.0}}:{{255.255.255.0}}`

- 中文：扫描带有自定义子网掩码的 IP 网络：

`arp-scan {{10.0.0.0}}:{{255.255.255.0}}`
