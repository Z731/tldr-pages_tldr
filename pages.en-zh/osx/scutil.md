# scutil

## English introduction

> Manage system configuration parameters.
> Necessitates to be root when setting configuration.
> More information: <https://ss64.com/osx/scutil.html>.

## 中文介绍

> 管理系统配置参数。
> 设置配置时必须是 root 权限。
> 更多信息：<https://ss64.com/osx/scutil.html>.

## Command examples

- EN: Display DNS Configuration:

`scutil --dns`

- 中文：显示 DNS 配置：

`scutil --dns`

- EN: Display proxy configuration:

`scutil --proxy`

- 中文：显示代理配置：

`scutil --proxy`

- EN: Get computer name:

`scutil --get ComputerName`

- 中文：获取计算机名称：

`scutil --get ComputerName`

- EN: Set computer name:

`sudo scutil --set ComputerName {{computer_name}}`

- 中文：设置计算机名称：

`sudo scutil --set ComputerName {{我的计算机名}}`

- EN: Get hostname:

`scutil --get HostName`

- 中文：获取主机名（HostName）：

`scutil --get HostName`

- EN: Set hostname:

`scutil --set HostName {{hostname}}`

- 中文：设置主机名：

`scutil --set HostName {{hostname}}`
