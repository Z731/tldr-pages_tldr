# sv

## English introduction

> Control a running runsv service.
> More information: <https://manpages.ubuntu.com/manpages/latest/man8/sv.8.html>.

## 中文介绍

> 控制正在运行的服务。
> 更多信息：<https://manpages.ubuntu.com/manpages/latest/man8/sv.8.html>.

## Command examples

- EN: Start a service:

`sudo sv up {{path/to/service}}`

- 中文：启动服务：

`sudo sv up {{目标目录 / 服务文件}}`

- EN: Stop a service:

`sudo sv down {{path/to/service}}`

- 中文：停止服务：

`sudo sv down {{目标目录 / 服务文件}}`

- EN: Get service status:

`sudo sv status {{path/to/service}}`

- 中文：获取服务状态：

`sudo sv status {{目标目录 / 服务文件}}`

- EN (no matching Chinese example): Reload a service:

`sudo sv reload {{path/to/service}}`

- EN (no matching Chinese example): Start a service, but only if it's not running and don't restart it if it stops:

`sudo sv once {{path/to/service}}`
