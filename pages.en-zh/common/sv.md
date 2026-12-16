# sv

## English

> Control a running runsv service.
> More information: <https://manpages.ubuntu.com/manpages/latest/man8/sv.8.html>.

- Start a service:

`sudo sv up {{path/to/service}}`

- Stop a service:

`sudo sv down {{path/to/service}}`

- Get service status:

`sudo sv status {{path/to/service}}`

- Reload a service:

`sudo sv reload {{path/to/service}}`

- Start a service, but only if it's not running and don't restart it if it stops:

`sudo sv once {{path/to/service}}`

## 中文

> 控制正在运行的服务。
> 更多信息：<https://manpages.ubuntu.com/manpages/latest/man8/sv.8.html>.

- 启动服务：

`sudo sv up {{目标目录 / 服务文件}}`

- 停止服务：

`sudo sv down {{目标目录 / 服务文件}}`

- 获取服务状态：

`sudo sv status {{目标目录 / 服务文件}}`
