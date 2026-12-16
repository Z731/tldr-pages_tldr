# pmset

## English introduction

> Configure macOS power management settings, as one might do in System Preferences > Energy Saver.
> Commands that modify settings must begin with `sudo`.
> More information: <https://ss64.com/osx/pmset.html>.

## 中文介绍

> 配置 macOS 电源管理设置，就像在系统首选项 > 节能程序中一样。
> 修改设置的命令必须以 `sudo` 开头。
> 更多信息：<https://ss64.com/osx/pmset.html>.

## Command examples

- EN: Display the current power management settings:

`pmset -g`

- 中文：显示当前电源管理设置：

`pmset -g`

- EN: Display the current power source and battery levels:

`pmset -g batt`

- 中文：显示当前电源和电池电量：

`pmset -g batt`

- EN: Put display to sleep immediately:

`pmset displaysleepnow`

- 中文：立即让显示器进入休眠状态：

`pmset displaysleepnow`

- EN: Set display to never sleep when on charger power:

`sudo pmset -c displaysleep 0`

- 中文：当充电器通电时，将显示器设置为从不休眠：

`sudo pmset -c displaysleep 0`

- EN: Set display to sleep after 15 minutes when on battery power:

`sudo pmset -b displaysleep 15`

- 中文：使用电池电源 15 分钟后将显示器设置为休眠：

`sudo pmset -b displaysleep 15`

- EN: Schedule computer to automatically wake up every weekday at 9 AM:

`sudo pmset repeat wake MTWRF 09:00:00`

- 中文：安排计算机在每个工作日上午 9 点自动唤醒：

`sudo pmset repeat wake MTWRF 09:00:00`

- EN: Restore to system defaults:

`sudo pmset -a displaysleep 10 disksleep 10 sleep 30 womp 1`

- 中文：还原为系统默认值：

`sudo pmset -a displaysleep 10 disksleep 10 sleep 30 womp 1`
