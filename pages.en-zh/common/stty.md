# stty

## English introduction

> Set options for a terminal device interface.
> More information: <https://www.gnu.org/software/coreutils/stty>.

## 中文介绍

> 设置终端设备接口的选项。
> 更多信息：<https://www.gnu.org/software/coreutils/stty>.

## Command examples

- EN (no matching Chinese example): Display all settings for the current terminal:

`stty --all`

- 中文（无匹配英文示例）：显示当前终端的所有设置：

`stty -a`

- EN: Set the number of rows or columns:

`stty {{rows|cols}} {{count}}`

- 中文：设置行数：

`stty rows {{行数}}`

- 中文（无匹配英文示例）：设置列数：

`stty cols {{列数}}`

- EN: Get the actual transfer speed of a device:

`stty --file {{path/to/device_file}} speed`

- 中文：获取设备的实际传输速度：

`stty -F {{目标 / 文件夹 / 驱动设备文件}} speed`

- EN: Reset all modes to reasonable values for the current terminal:

`stty sane`

- 中文：将当前终端的所有模式重置为合理值：

`stty sane`
