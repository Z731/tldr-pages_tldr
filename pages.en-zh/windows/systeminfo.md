# systeminfo

## English introduction

> Display operating system configuration for a local or remote machine.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/systeminfo>.

## 中文介绍

> 显示本地或远程计算机的操作系统配置。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/systeminfo>.

## Command examples

- EN: Display system configuration for the local machine:

`systeminfo`

- 中文：显示本地计算机的操作系统配置：

`systeminfo`

- EN: Display system configuration in a specified output format:

`systeminfo /fo {{table|list|csv}}`

- 中文：以指定的输出格式显示系统配置：

`systeminfo /fo {{table|list|csv}}`

- EN: Display system configuration for a remote machine:

`systeminfo /s {{remote_name}} /u {{username}} /p {{password}}`

- 中文：显示远程计算机的系统配置：

`systeminfo /s {{远程主机名}} /u {{用户名}} /p {{密码}}`

- EN: Display detailed usage information:

`systeminfo /?`

- 中文：显示详细的帮助信息：

`systeminfo /?`
