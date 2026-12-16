# systemsetup

## English introduction

> Configure System Preferences machine settings.
> More information: <https://support.apple.com/guide/remote-desktop/about-systemsetup-apd95406b8d/mac>.

## 中文介绍

> 配置系统首选项计算机设置。
> 更多信息：<https://support.apple.com/guide/remote-desktop/about-systemsetup-apd95406b8d/mac>.

## Command examples

- EN: Enable remote login (SSH):

`systemsetup -setremotelogin on`

- 中文：启用远程登录（SSH）：

`systemsetup -setremotelogin on`

- EN: Specify timezone, NTP Server and enable network time:

`systemsetup -settimezone "{{US/Pacific}}" -setnetworktimeserver {{us.pool.ntp.org}} -setusingnetworktime on`

- 中文：指定时区、NTP 服务器并启用网络时间：

`systemsetup -settimezone {{美国 / 太平洋}} -setnetworktimeserver {{us.pool.ntp.org}} -setusingnetworktime on`

- EN: Make the machine never sleep and automatically restart on power failure or kernel panic:

`systemsetup -setsleep off -setrestartpowerfailure on -setrestartfreeze on`

- 中文：使机器从不休眠，并在电源故障或内核死机时自动重新启动：

`systemsetup -setsleep off -setrestartpowerfailure on -setrestartfreeze on`

- EN: List valid startup disks:

`systemsetup -liststartupdisks`

- 中文：disks 选择启动：

`systemsetup -liststartupdisks`

- EN: Specify a new startup disk:

`systemsetup -setstartupdisk {{path}}`

- 中文：指定新的启动盘：

`systemsetup -setstartupdisk {{路径}}`
