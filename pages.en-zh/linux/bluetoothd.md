# bluetoothd

## English introduction

> Daemon to manage bluetooth devices.
> More information: <https://manned.org/bluetoothd>.

## 中文介绍

> 管理蓝牙设备的守护进程。
> 更多信息：<https://manned.org/bluetoothd>.

## Command examples

- EN: Start the daemon:

`bluetoothd`

- 中文：启动守护进程：

`bluetoothd`

- EN: Start the daemon, logging to `stdout`:

`bluetoothd --nodetach`

- 中文：启动守护进程，日志输出到标准输出：

`bluetoothd --nodetach`

- EN: Start the daemon with a specific configuration file (defaults to `/etc/bluetooth/main.conf`):

`bluetoothd --configfile {{path/to/file}}`

- 中文：指定一个配置文件启动守护进程（默认是 `/etc/bluetooth/main.conf`）：

`bluetoothd --configfile {{配置文件}}`

- EN: Start the daemon with verbose output to `stderr`:

`bluetoothd --debug`

- 中文：启动守护进程并将详细信息输出到标准错误：

`bluetoothd --debug`

- EN: Start the daemon with verbose output coming from specific files in the bluetoothd or plugins source:

`bluetoothd --debug={{path/to/file1}}:{{path/to/file2}}:{{path/to/file3}}`

- 中文：使用来自 bluetoothd 或插件源中特定文件启动守护进程并输出详细信息：

`bluetoothd --debug={{文件一}}:{{文件二}}:{{文件三}}`
