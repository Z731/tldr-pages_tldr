# airmon-ng

## English introduction

> Activate monitor mode on wireless network devices.
> Part of `aircrack-ng`.
> More information: <https://www.aircrack-ng.org/doku.php?id=airmon-ng>.

## 中文介绍

> 激活无线网络设备的监控模式。
> 更多信息：<https://www.aircrack-ng.org/doku.php?id=airmon-ng>.

## Command examples

- EN: List wireless devices and their statuses:

`sudo airmon-ng`

- 中文：列出无线设备和它们的状态：

`sudo airmon-ng`

- EN: Turn on monitor mode for a specific device:

`sudo airmon-ng start {{wlan0}}`

- 中文：为一个特定的设备打开监控模式：

`sudo airmon-ng start {{wlan0}}`

- EN: Kill disturbing processes that use wireless devices:

`sudo airmon-ng check kill`

- 中文：关闭使用无线设备的干扰进程：

`sudo airmon-ng check kill`

- EN: Turn off monitor mode for a specific network interface:

`sudo airmon-ng stop {{wlan0mon}}`

- 中文：关闭某个特定网络接口的监控模式：

`sudo airmon-ng stop {{wlan0mon}}`
