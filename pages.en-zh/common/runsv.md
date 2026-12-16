# runsv

## English introduction

> Start and manage a runit service.
> More information: <https://manpages.ubuntu.com/manpages/latest/man8/runsv.8.html>.

## 中文介绍

> 启动和管理 runit 服务。
> 更多信息：<https://manpages.ubuntu.com/manpages/latest/man8/runsv.8.html>.

## Command examples

- EN: Start a runit service as the current user:

`runsv {{path/to/service}}`

- 中文：以当前用户身份启动 runit 服务：

`runsv {{目录 / 服务文件}}`

- EN: Start a runit service as root:

`sudo runsv {{path/to/service}}`

- 中文：以 root 用户身份启动 runit 服务：

`sudo runsv {{目录 / 服务文件}}`
