# cmd

## English introduction

> Android service manager.
> More information: <https://cs.android.com/android/platform/superproject/+/master:frameworks/native/cmds/cmd/>.

## 中文介绍

> Android 服务管理器。
> 更多信息：<https://cs.android.com/android/platform/superproject/+/master:frameworks/native/cmds/cmd/>.

## Command examples

- EN: [l]ist all running services:

`cmd -l`

- 中文：列出所有正在运行的服务：

`cmd -l`

- EN: Call a specific service:

`cmd {{service}}`

- 中文：调用指定服务：

`cmd {{alarm}}`

- EN: Call a service with specific arguments:

`cmd {{service}} {{arg1 arg2 ...}}`

- 中文：调用服务同时传递参数：

`cmd {{vibrator}} {{vibrate 300}}`
