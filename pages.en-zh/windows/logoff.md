# logoff

## English introduction

> Terminate a login session.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/logoff>.

## 中文介绍

> 注销登录会话。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/logoff>.

## Command examples

- EN: Terminate the current session:

`logoff`

- 中文：注销当前会话：

`logoff`

- EN: Terminate a session by its name or id:

`logoff {{session_name|session_id}}`

- 中文：通过名称和 id 注销会话：

`logoff {{会话名|会话 id}}`

- EN: Terminate a session on a specific server connected through RDP:

`logoff {{session_name|session_id}} /server:{{servername}}`

- 中文：在通过 RDP 连接的特定服务器上注销会话：

`logoff {{会话名|会话 id}} /server:{{服务器名}}`
