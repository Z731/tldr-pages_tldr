# chage

## English introduction

> Change user account and password expiry information.
> More information: <https://manned.org/chage>.

## 中文介绍

> 更改用户账户和密码到期信息。
> 更多信息：<https://manned.org/chage>.

## Command examples

- EN: List password information for the user:

`chage --list {{username}}`

- 中文：列出用户的密码信息：

`chage --list {{用户名}}`

- EN: Enable password expiration in 10 days:

`sudo chage --maxdays {{10}} {{username}}`

- 中文：启用密码在 10 天内过期：

`sudo chage --maxdays {{10}} {{用户名}}`

- EN: Disable password expiration:

`sudo chage --maxdays {{-1}} {{username}}`

- 中文：关闭密码过期：

`sudo chage --maxdays {{-1}} {{用户名}}`

- EN: Set account expiration date:

`sudo chage --expiredate {{YYYY-MM-DD}} {{username}}`

- 中文：设置账户到期日期：

`sudo chage --expiredate {{YYYY-MM-DD}} {{用户名}}`

- EN: Force user to change password on next log in:

`sudo chage --lastday {{0}} {{username}}`

- 中文：强制用户在下次登录时更改密码：

`sudo chage --lastday {{0}} {{用户名}}`
