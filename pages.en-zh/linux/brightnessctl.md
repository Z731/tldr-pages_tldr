# brightnessctl

## English introduction

> Utility for reading and controlling device brightness for GNU/Linux operating systems.
> More information: <https://github.com/Hummer12007/brightnessctl>.

## 中文介绍

> GUN/Linux 操作系统上用来读取和控制设备亮度的实用工具。
> 更多信息：<https://github.com/Hummer12007/brightnessctl>.

## Command examples

- EN: List devices with changeable brightness:

`brightnessctl --list`

- 中文：列出亮度可变的设备：

`brightnessctl --list`

- EN: Print the current brightness of the display backlight:

`brightnessctl get`

- 中文：打印显示器当前亮度：

`brightnessctl get`

- EN: Set the brightness of the display backlight to a specified percentage within range:

`brightnessctl set {{50%}}`

- 中文：将显示器背光的亮度设置为指定的百分比：

`brightnessctl set {{50%}}`

- EN: Increase brightness by a specified increment:

`brightnessctl set {{+10%}}`

- 中文：按指定的增量增加亮度：

`brightnessctl set {{+10%}}`

- EN: Decrease brightness by a specified decrement:

`brightnessctl set {{10%-}}`

- 中文：将亮度降低指定的递减量：

`brightnessctl set {{10%-}}`
