# ac

## English introduction

> Print statistics on how long users have been connected.
> More information: <https://www.gnu.org/software/acct/manual/accounting.html#ac>.

## 中文介绍

> 打印用户连接时长数据。
> 更多信息：<https://www.gnu.org/software/acct/manual/accounting.html#ac>.

## Command examples

- EN: Print how long the current user has been connected in hours:

`ac`

- 中文：以小时为单位打印当前用户连接时间：

`ac`

- EN: Print how long users have been connected in hours:

`ac --individual-totals`

- 中文：以小时为单位打印所有用户连接时间：

`ac --individual-totals`

- EN: Print how long a particular user has been connected in hours:

`ac --individual-totals {{username}}`

- 中文：以小时为单位打印特定用户连接时间：

`ac --individual-totals {{用户名}}`

- EN: Print how long a particular user has been connected in hours per day (with total):

`ac --daily-totals --individual-totals {{username}}`

- 中文：以小时为单位打印特定用户每天连接时间：

`ac --daily-totals --individual-totals {{用户名}}`

- EN: Also display additional details:

`ac --compatibility`

- 中文：显示附加明细：

`ac --compatibility`
