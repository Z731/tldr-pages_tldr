# driverquery

## English introduction

> Display information about installed device drivers.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/driverquery>.

## 中文介绍

> 显示已安装设备驱动程序的信息。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/driverquery>.

## Command examples

- EN: Display a list of all installed device drivers:

`driverquery`

- 中文：显示所有已安装设备驱动程序的列表：

`driverquery`

- EN: Display a list of drivers in the specified format:

`driverquery /fo {{table|list|csv}}`

- 中文：以指定格式显示驱动程序的列表：

`driverquery /fo {{table|list|csv}}`

- EN: Display a list of drivers with a column to indicate if they are signed:

`driverquery /si`

- 中文：显示带有列的驱动程序列表，以表明它们是否已签名：

`driverquery /si`

- EN: Exclude the header in the output list:

`driverquery /nh`

- 中文：排除输出列表中的标题：

`driverquery /nh`

- EN: Display a list of drivers for a remote machine:

`driverquery /s {{hostname}} /u {{username}} /p {{password}}`

- 中文：显示远程计算机的驱动程序列表：

`driverquery /s {{主机名}} /u {{用户名}} /p {{密码}}`

- EN: Display a list of drivers with verbose information:

`driverquery /v`

- 中文：显示详细信息的驱动程序列表：

`driverquery /v`

- EN: Display detailed usage information:

`driverquery /?`

- 中文：显示详细的使用信息：

`driverquery /?`
