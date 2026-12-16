# networksetup

## English introduction

> Configuration tool for Network System Preferences.
> More information: <https://support.apple.com/guide/remote-desktop/about-networksetup-apdd0c5a2d5/mac>.

## 中文介绍

> 网络系统首选项配置工具。
> 更多信息：<https://support.apple.com/guide/remote-desktop/about-networksetup-apdd0c5a2d5/mac>.

## Command examples

- EN: List available network service providers (Ethernet, Wi-Fi, Bluetooth, etc):

`networksetup -listallnetworkservices`

- 中文：列出可用的网络服务源（以太网、Wi-Fi、蓝牙等）：

`networksetup -listallnetworkservices`

- EN: Show network settings for a particular networking device:

`networksetup -getinfo "{{Wi-Fi}}"`

- 中文：显示特定网络设备的配置信息：

`networksetup -getinfo "{{Wi-Fi}}"`

- EN: Get currently connected Wi-Fi network name (Wi-Fi device usually en0 or en1):

`networksetup -getairportnetwork {{en0}}`

- 中文：获取当前连接的 Wi-Fi 网络名称（Wi-Fi 设备通常为 en0 或 en1）：

`networksetup -getairportnetwork {{en0}}`

- EN: Connect to a particular Wi-Fi network:

`networksetup -setairportnetwork {{en0}} {{Airport Network SSID}} {{password}}`

- 中文：连接到给定的 Wi-Fi 网络 Connect to a particular Wi-Fi network：

`networksetup -setairportnetwork {{en0}} "{{无线网 SSID}}" {{密码}}`
