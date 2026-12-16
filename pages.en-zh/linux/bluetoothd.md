# bluetoothd

## English

> Daemon to manage bluetooth devices.
> More information: <https://manned.org/bluetoothd>.

- Start the daemon:

`bluetoothd`

- Start the daemon, logging to `stdout`:

`bluetoothd --nodetach`

- Start the daemon with a specific configuration file (defaults to `/etc/bluetooth/main.conf`):

`bluetoothd --configfile {{path/to/file}}`

- Start the daemon with verbose output to `stderr`:

`bluetoothd --debug`

- Start the daemon with verbose output coming from specific files in the bluetoothd or plugins source:

`bluetoothd --debug={{path/to/file1}}:{{path/to/file2}}:{{path/to/file3}}`

## 中文

> 管理蓝牙设备的守护进程。
> 更多信息：<https://manned.org/bluetoothd>.

- 启动守护进程：

`bluetoothd`

- 启动守护进程，日志输出到标准输出：

`bluetoothd --nodetach`

- 指定一个配置文件启动守护进程（默认是 `/etc/bluetooth/main.conf`）：

`bluetoothd --configfile {{配置文件}}`

- 启动守护进程并将详细信息输出到标准错误：

`bluetoothd --debug`

- 使用来自 bluetoothd 或插件源中特定文件启动守护进程并输出详细信息：

`bluetoothd --debug={{文件一}}:{{文件二}}:{{文件三}}`
