# shutdown

## English introduction

> Shutdown and reboot the system.
> More information: <https://ss64.com/osx/shutdown.html>.

## 中文介绍

> 关闭并重新启动系统。
> 更多信息：<https://ss64.com/osx/shutdown.html>.

## Command examples

- EN: Power off (halt) immediately:

`shutdown -h now`

- 中文：立即关机：

`shutdown -h now`

- EN: Sleep immediately:

`shutdown -s now`

- 中文：立即休眠：

`shutdown -s now`

- EN: Reboot immediately:

`shutdown -r now`

- 中文：立即重启：

`shutdown -r now`

- EN: Reboot in 5 minutes:

`shutdown -r "+{{5}}"`

- 中文：倒计时 5 分钟重启：

`shutdown -r +{{5}}`

- EN: Power off (halt) at 1:00 pm (Uses 24h clock):

`shutdown -h {{1300}}`

- 中文：在下午 1:00（使用 24 小时时钟）关机：

`shutdown -h {{1300}}`

- EN: Reboot on May 10th 2042 at 11:30 am (Input format: YYMMDDHHMM):

`shutdown -r {{4205101130}}`

- 中文：在 2042 年 5 月 10 日上午 11:30 重新启动（输入格式：年年月月日日时时分分）：

`shutdown -r {{4205101130}}`
