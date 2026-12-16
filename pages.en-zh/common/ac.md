# ac

## English introduction

> Print statistics on how long users have been connected.
> More information: <https://man.openbsd.org/ac>.

## 中文介绍

> 打印用户连接时间的统计数据。
> 更多信息：<https://man.openbsd.org/ac>.

## Command examples

- EN: Print how long the current user has been connected in hours:

`ac`

- 中文：打印当前用户连接的时间，以小时为单位：

`ac`

- EN: Print how long users have been connected in hours:

`ac -p`

- 中文：打印用户连接的时间，以小时为单位：

`ac -p`

- EN: Print how long a particular user has been connected in hours:

`ac -p {{username}}`

- 中文：打印一个特定用户的连接时间，以小时为单位：

`ac -p {{用户名}}`

- EN: Print how long a particular user has been connected in hours per day (with total):

`ac -dp {{username}}`

- 中文：打印一个特定用户每天连接的时间，以小时为单位（包括总数）：

`ac -dp {{用户名}}`
