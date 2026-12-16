# bluetoothctl

## English introduction

> Manage Bluetooth devices from the command-line.
> More information: <https://bitbucket.org/serkanp/bluetoothctl>.

## 中文介绍

> 从命令行管理蓝牙设备。
> 更多信息：<https://bitbucket.org/serkanp/bluetoothctl>.

## Command examples

- EN: Enter the `bluetoothctl` shell:

`bluetoothctl`

- 中文：进入 bluetoothctl 外壳程序：

`bluetoothctl`

- EN: List all known devices:

`bluetoothctl devices`

- 中文：列出设备：

`bluetoothctl -- devices`

- EN (no matching Chinese example): Power the Bluetooth controller on or off:

`bluetoothctl power {{on|off}}`

- EN: Pair with a device:

`bluetoothctl pair {{mac_address}}`

- 中文：与一个设备配对：

`bluetoothctl -- pair {{mac 地址}}`

- EN: Remove a device:

`bluetoothctl remove {{mac_address}}`

- 中文：移除一个设备：

`bluetoothctl -- remove {{mac 地址}}`

- EN: Connect to a paired device:

`bluetoothctl connect {{mac_address}}`

- 中文：连接一个已配对的设备：

`bluetoothctl -- connect {{mac 地址}}`

- EN: Disconnect from a paired device:

`bluetoothctl disconnect {{mac_address}}`

- 中文：断开一个已配对的设备：

`bluetoothctl -- disconnect {{mac 地址}}`

- EN (no matching Chinese example): Display help:

`bluetoothctl help`
