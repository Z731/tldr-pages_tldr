# logger

## English introduction

> Add messages to syslog (/var/log/syslog).
> More information: <https://manned.org/logger>.

## 中文介绍

> 向系统日志增加记录（/var/log/syslog）。
> 更多信息：<https://manned.org/logger>.

## Command examples

- EN: Log a message to syslog:

`logger {{message}}`

- 中文：向系统日志增加记录：

`logger {{消息内容}}`

- EN: Take input from `stdin` and log to syslog:

`echo {{log_entry}} | logger`

- 中文：从 stdin 获取输入并记录到系统日志 syslog：

`echo {{记录内容}} | logger`

- EN: Send the output to a remote syslog server running at a given port. Default port is 514:

`echo {{log_entry}} | logger --server {{hostname}} --port {{port}}`

- 中文：将输出发送到在给定端口上运行的远程系统日志服务器。默认端口为 514：

`echo {{记录内容}} | logger -h {{服务器名}} -P {{端口}}`

- EN: Use a specific tag for every line logged. Default is the name of logged in user:

`echo {{log_entry}} | logger --tag {{tag}}`

- 中文：对记录的每一行使用特定的标签。默认值是登录用户的名：

`echo {{记录内容}} | logger -t {{标签}}`

- EN: Log messages with a given priority. Default is `user.notice`. See `man logger` for all priority options:

`echo {{log_entry}} | logger --priority {{user.warning}}`

- 中文：以给定的错误等级记录消息。默认是 `user.notice`. 使用 `man logger` 查询所有可选等级：

`echo {{记录内容}} | logger -p {{user.warning}}`
