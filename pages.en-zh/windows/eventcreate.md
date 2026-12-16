# eventcreate

## English introduction

> Create custom entries in the event log.
> Event IDs can be any number between 1 and 1000.
> More information: <https://learn.microsoft.com/windows-server/administration/windows-commands/eventcreate>.

## 中文介绍

> 在事件日志中创建自定义条目。
> 事件 ID 可以是 1 到 1000 之间的任意数值。
> 更多信息：<https://learn.microsoft.com/windows-server/administration/windows-commands/eventcreate>.

## Command examples

- EN: Create a new event with a given ID (1-1000) in the log:

`eventcreate /t {{success|error|warning|information}} /id {{id}} /d "{{message}}"`

- 中文：在日志中创建一个具有给定 id（1-1000）的新事件：

`eventcreate /t {{success|error|warning|information}} /id {{id}} /d "{{消息}}"`

- EN: Create an event in a specific event log:

`eventcreate /l {{log_name}} /t {{type}} /id {{id}} /d "{{message}}"`

- 中文：在特定事件日志中创建事件：

`eventcreate /l {{日志名}} /t {{类型}} /id {{id}} /d "{{消息}}"`

- EN: Create an event with a specific source:

`eventcreate /so {{source_name}} /t {{type}} /id {{id}} /d "{{message}}"`

- 中文：为新创建的事件指定来源：

`eventcreate /so {{来源名}} /t {{类型}} /id {{id}} /d "{{消息}}"`

- EN: Create an event in a remote machine's event log:

`eventcreate /s {{hostname}} /u {{username}} /p {{password}} /t {{type}} /id {{id}} /d "{{message}}"`

- 中文：在远程计算机的事件日志中创建事件：

`eventcreate /s {{主机名}} /u {{用户名}} /p {{密码}} /t {{类型}} /id {{id}} /d "{{消息}}"`
