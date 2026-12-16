# write

## English introduction

> Write a message on the terminal of a specified logged in user (ctrl-C to stop writing messages).
> Use the `who` command to find out all terminal_ids of all active users active on the system. See also `mesg`.
> More information: <https://manned.org/write>.

## 中文介绍

> 向某个终端上的特定用户的屏幕写入信息（Ctrl-C 来停止写入）。
> 使用 `who` 命令来获取所有活动用户的终端 id. 参见 `mesg`.
> 更多信息：<https://manned.org/write>.

## Command examples

- EN: Send a message to a given user on a given terminal id:

`write {{username}} {{terminal_id}}`

- 中文：向指定的终端 ID 上的指定用户写入信息：

`write {{username}} {{terminal_id}}`

- EN: Send message to "testuser" on terminal `/dev/tty/5`:

`write {{testuser}} {{tty/5}}`

- 中文：向终端 "/dev/tty/5" 上的用户 "testuser" 发送信息：

`write {{testuser}} {{tty/5}}`

- EN: Send message to "johndoe" on pseudo terminal `/dev/pts/5`:

`write {{johndoe}} {{pts/5}}`

- 中文：向伪终端 "/dev/pts/5" 上的用户 "johndoe" 发送信息：

`write {{johndoe}} {{pts/5}}`
