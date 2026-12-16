# getmac

## English introduction

> Display the MAC addresses of a system.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/getmac>.

## 中文介绍

> 显示系统的 MAC 地址。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/getmac>.

## Command examples

- EN: Display the MAC addresses for the current system:

`getmac`

- 中文：显示当前系统的 MAC 地址：

`getmac`

- EN: Display the details in a specific format:

`getmac /fo {{table|list|csv}}`

- 中文：以特定格式显示详细信息：

`getmac /fo {{table|list|csv}}`

- EN: Exclude the header in the output list:

`getmac /nh`

- 中文：排除输出列表中的标题：

`getmac /nh`

- EN: Display the MAC addresses for a remote machine:

`getmac /s {{hostname}} /u {{username}} /p {{password}}`

- 中文：显示一个远程主机的 MAC 地址：

`getmac /s {{主机名}} /u {{用户名}} /p {{密码}}`

- EN: Display the MAC addresses with verbose information:

`getmac /v`

- 中文：详细显示 MAC 地址信息：

`getmac /v`

- EN: Display detailed usage information:

`getmac /?`

- 中文：显示详细的帮助信息：

`getmac /?`
