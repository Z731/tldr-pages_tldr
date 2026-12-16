# ansiweather

## English introduction

> A shell script for displaying the current weather conditions in your terminal.
> More information: <https://github.com/fcambus/ansiweather>.

## 中文介绍

> 一个 shell 脚本，用于在终端中显示当前的天气状况。
> 更多信息：<https://github.com/fcambus/ansiweather>.

## Command examples

- EN: Display a forecast using metric units for the next five days for Rzeszow, Poland:

`ansiweather -u {{metric}} -f {{5}} -l {{Rzeszow,PL}}`

- 中文：使用公制单位显示 Rzeszow, Poland 接下来 5 天的天气预报：

`ansiweather -u {{metric}} -f {{5}} -l {{Rzeszow,PL}}`

- EN: Display a forecast showing symbols and daylight data for your current location:

`ansiweather -s {{true}} -d {{true}}`

- 中文：显示带符号和日光数据信息的天气预报：

`ansiweather -s {{true}} -d {{true}}`

- EN: Display a forecast showing wind and humidity data for your current location:

`ansiweather -w {{true}} -h {{true}}`

- 中文：显示带风力等级和湿度信息的天气预报：

`ansiweather -w {{true}} -h {{true}}`
