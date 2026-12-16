# airpaste

## English introduction

> Share messages and files on the same network using mDNS.
> More information: <https://github.com/mafintosh/airpaste>.

## 中文介绍

> 在同一网络下共享信息和文件。
> 更多信息：<https://github.com/mafintosh/airpaste>.

## Command examples

- EN: Wait for a message and display it when received:

`airpaste`

- 中文：等待接收消息并显示接收到的信息：

`airpaste`

- EN: Send text:

`echo {{text}} | airpaste`

- 中文：发送文本：

`echo {{文本}} | airpaste`

- EN: Send a file:

`airpaste < {{path/to/file}}`

- 中文：发送文件：

`airpaste < {{文件的路径}}`

- EN: Receive a file:

`airpaste > {{path/to/file}}`

- 中文：接收文件：

`airpaste > {{文件的路径}}`

- EN: Create or join a channel:

`airpaste {{channel_name}}`

- 中文：创建 / 加入频道：

`airpaste {{频道名}}`
