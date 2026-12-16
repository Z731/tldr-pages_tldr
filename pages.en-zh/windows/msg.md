# msg

## English introduction

> Send a message to a specific user or session.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/msg>.

## 中文介绍

> 向指定的用户或会话发送信息。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/msg>.

## Command examples

- EN: Send a message to a specified user or session:

`msg {{username|session_name|session_id}} {{message}}`

- 中文：向指定的用户或会话发送信息：

`msg {{用户名|会话名|会话 id}} {{信息}}`

- EN: Send a message from `stdin`:

`echo "{{message}}" | msg {{username|session_name|session_id}}`

- 中文：从标准输入发送信息：

`echo "{{信息}}" | msg {{用户名|会话名|会话 id}}`

- EN: Send a message to a specific server:

`msg /server:{{server_name}} {{username|session_name|session_id}}`

- 中文：向指定的服务器发送消息：

`msg /server:{{服务器名称}} {{用户名|会话名|会话 id}}`

- EN: Send a message to all users of the current machine:

`msg *`

- 中文：向当前计算机的所有用户发送消息：

`msg *`

- EN: Set a delay in seconds for a message:

`msg /time:{{seconds}}`

- 中文：设置发送消息的延迟：

`msg /time:{{秒}}`
