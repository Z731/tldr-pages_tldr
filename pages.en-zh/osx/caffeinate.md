# caffeinate

## English introduction

> Prevent macOS from sleeping.
> More information: <https://ss64.com/osx/caffeinate.html>.

## 中文介绍

> 防止 Mac 进入休眠模式。
> 更多信息：<https://ss64.com/osx/caffeinate.html>.

## Command examples

- EN: Prevent from sleeping for 1 hour (3600 seconds):

`caffeinate -u -t {{3600}}`

- 中文：防止进入休眠模式 , 1 小时内（3600 秒）：

`caffeinate -u -t {{3600}}`

- EN: Prevent from sleeping until a command completes:

`caffeinate -s "{{command}}"`

- 中文：在指定命令执行完前，禁止进入休眠：

`caffeinate -s {{命令}}`

- EN: Prevent from sleeping (use `Ctrl + C` to exit):

`caffeinate -i`

- 中文：在你按 Ctrl-C 之前禁止进入休眠模式：

`caffeinate -i`

- EN (no matching Chinese example): Prevent disk from sleeping (use `Ctrl + C` to exit):

`caffeinate -m`
