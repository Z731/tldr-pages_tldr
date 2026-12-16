# ac

## English

> Print statistics on how long users have been connected.
> More information: <https://www.gnu.org/software/acct/manual/accounting.html#ac>.

- Print how long the current user has been connected in hours:

`ac`

- Print how long users have been connected in hours:

`ac --individual-totals`

- Print how long a particular user has been connected in hours:

`ac --individual-totals {{username}}`

- Print how long a particular user has been connected in hours per day (with total):

`ac --daily-totals --individual-totals {{username}}`

- Also display additional details:

`ac --compatibility`

## 中文

> 打印用户连接时长数据。
> 更多信息：<https://www.gnu.org/software/acct/manual/accounting.html#ac>.

- 以小时为单位打印当前用户连接时间：

`ac`

- 以小时为单位打印所有用户连接时间：

`ac --individual-totals`

- 以小时为单位打印特定用户连接时间：

`ac --individual-totals {{用户名}}`

- 以小时为单位打印特定用户每天连接时间：

`ac --daily-totals --individual-totals {{用户名}}`

- 显示附加明细：

`ac --compatibility`
