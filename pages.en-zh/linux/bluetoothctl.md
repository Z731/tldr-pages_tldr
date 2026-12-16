# bluetoothctl

## English

> Manage Bluetooth devices from the command-line.
> More information: <https://bitbucket.org/serkanp/bluetoothctl>.

- Enter the `bluetoothctl` shell:

`bluetoothctl`

- List all known devices:

`bluetoothctl devices`

- Power the Bluetooth controller on or off:

`bluetoothctl power {{on|off}}`

- Pair with a device:

`bluetoothctl pair {{mac_address}}`

- Remove a device:

`bluetoothctl remove {{mac_address}}`

- Connect to a paired device:

`bluetoothctl connect {{mac_address}}`

- Disconnect from a paired device:

`bluetoothctl disconnect {{mac_address}}`

- Display help:

`bluetoothctl help`

## 中文

> 从命令行管理蓝牙设备。
> 更多信息：<https://bitbucket.org/serkanp/bluetoothctl>.

- 进入 bluetoothctl 外壳程序：

`bluetoothctl`

- 列出设备：

`bluetoothctl -- devices`

- 与一个设备配对：

`bluetoothctl -- pair {{mac 地址}}`

- 移除一个设备：

`bluetoothctl -- remove {{mac 地址}}`

- 连接一个已配对的设备：

`bluetoothctl -- connect {{mac 地址}}`

- 断开一个已配对的设备：

`bluetoothctl -- disconnect {{mac 地址}}`
