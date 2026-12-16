# mongod

## English introduction

> The MongoDB database server.
> More information: <https://docs.mongodb.com/manual/reference/program/mongod>.

## 中文介绍

> MongoDB 数据库服务器。
> 更多信息：<https://docs.mongodb.com/manual/reference/program/mongod>.

## Command examples

- EN: Specify a config file:

`mongod --config {{path/to/file}}`

- 中文：指定配置文件：

`mongod --config {{filename}}`

- EN: Specify the port to listen on:

`mongod --port {{port}}`

- 中文：指定要监听的端口：

`mongod --port {{port}}`

- EN: Specify database profiling level. 0 is off, 1 is only slow operations, 2 is all:

`mongod --profile {{0|1|2}}`

- 中文：指定数据库分析级别，用于性能调优分析。 0 - 关闭，1 - 仅是记录慢速操作，2 - 全部：

`mongod --profile {{0|1|2}}`
