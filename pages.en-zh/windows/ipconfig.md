# ipconfig

## English introduction

> Display and manage the network configuration of Windows.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/ipconfig>.

## 中文介绍

> 显示和管理 Windows 的网络配置。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/ipconfig>.

## Command examples

- EN: Show a list of network adapters:

`ipconfig`

- 中文：显示网络适配器列表：

`ipconfig`

- EN: Show a detailed list of network adapters:

`ipconfig /all`

- 中文：显示网络适配器的详细列表：

`ipconfig /all`

- EN: Renew the IP addresses for a network adapter:

`ipconfig /renew {{adapter}}`

- 中文：为一个网络适配器重新获取 IP 地址：

`ipconfig /renew {{适配器}}`

- EN: Free up the IP addresses for a network adapter:

`ipconfig /release {{adapter}}`

- 中文：为一个网络适配器释放 IP 地址：

`ipconfig /release {{适配器}}`

- EN: Remove all data from the DNS cache:

`ipconfig /flushdns`

- 中文：清除所有 DNS 缓存：

`ipconfig /flushdns`
