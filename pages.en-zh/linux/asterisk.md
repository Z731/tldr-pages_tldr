# asterisk

## English

> Telephone and exchange (phone) server.
> Used for running the server itself, and managing an already running instance.
> More information: <https://wiki.asterisk.org/wiki/display/AST/Home>.

- [R]econnect to a running server, and turn on logging 3 levels of [v]erbosity:

`asterisk -r -vvv`

- [R]econnect to a running server, run a single command, and return:

`asterisk -r -x "{{command}}"`

- Show chan_SIP clients (phones):

`asterisk -r -x "sip show peers"`

- Show active calls and channels:

`asterisk -r -x "core show channels"`

- Show voicemail mailboxes:

`asterisk -r -x "voicemail show users"`

- Terminate a channel:

`asterisk -r -x "hangup request {{channel_ID}}"`

- Reload chan_SIP configuration:

`asterisk -r -x "sip reload"`

## 中文

> 电话和交换（手机）服务器。
> 用于管理服务器自身和管理已经在运行的实例。
> 更多信息：<https://wiki.asterisk.org/wiki/display/AST/Home>.

- 重新连接一个正在运行的服务器，并打开 3 级的日志详细度：

`asterisk -r -vvv`

- 重新连接一个正在运行的服务器，执行一个命令，然后返回：

`asterisk -r -x "{{命令}}"`

- 显示 chan_SIP 客户端（手机）：

`asterisk -r -x "sip show peers"`

- 显示激活的通话和频道：

`asterisk -r -x "core show channels"`

- 显示语音邮箱：

`asterisk -r -x "voicemail show users"`

- 终止一个频道：

`asterisk -r -x "hangup request {{频道 ID}}"`

- 重新载入 chan_SIP 设置：

`asterisk -r -x "sip reload"`
