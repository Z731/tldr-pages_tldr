# authconfig

## English introduction

> A CLI interface for configuring system authentication resources.
> More information: <https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/system-level_authentication_guide/authconfig-install>.

## 中文介绍

> 用于设置系统认证资源的命令行界面。
> 更多信息：<https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/system-level_authentication_guide/authconfig-install>.

## Command examples

- EN: Display the current configuration (or dry run):

`authconfig --test`

- 中文：显示当前的配置（或空运行）：

`authconfig --test`

- EN: Configure the server to use a different password hashing algorithm:

`authconfig --update --passalgo={{algorithm}}`

- 中文：设置服务器使用另一种不同的密码散列算法：

`authconfig --update --passalgo={{算法名}}`

- EN: Enable LDAP authentication:

`authconfig --update --enableldapauth`

- 中文：启用 LDAP 认证：

`authconfig --update --enableldapauth`

- EN: Disable LDAP authentication:

`authconfig --update --disableldapauth`

- 中文：关闭 LDAP 认证：

`authconfig --update --disableldapauth`

- EN: Enable Network Information Service (NIS):

`authconfig --update --enablenis`

- 中文：开启网络信息服务（NIS）：

`authconfig --update --enablenis`

- EN: Enable Kerberos:

`authconfig --update --enablekrb5`

- 中文：开启 Kerberos：

`authconfig --update --enablekrb5`

- EN: Enable Winbind (Active Directory) authentication:

`authconfig --update --enablewinbindauth`

- 中文：开启 Winbind（活动目录）认证：

`authconfig --update --enablewinbindauth`

- EN: Enable local authorization:

`authconfig --update --enablelocauthorize`

- 中文：开启本地认证：

`authconfig --update --enablelocauthorize`
