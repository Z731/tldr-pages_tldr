# etcd

## English introduction

> A distributed, reliable key-value store for the most critical data of a distributed system.
> More information: <https://etcd.io>.

## 中文介绍

> 分布式，可靠的键值存储，用于分布式系统中存储最关键的数据。
> 更多信息：<https://etcd.io>.

## Command examples

- EN: Start a single-node etcd cluster:

`etcd`

- 中文：启动单节点 etcd 集群：

`etcd`

- EN: Start a single-node etcd cluster, listening for client requests on a custom URL:

`etcd --advertise-client-urls {{https://127.0.0.1:1234}} --listen-client-urls {{https://127.0.0.1:1234}}`

- 中文：启动一个单节点 etcd 集群，在自定义 URL 上侦听客户端请求：

`etcd --advertise-client-urls {{https://127.0.0.1:1234}} --listen-client-urls {{https://127.0.0.1:1234}}`

- EN: Start a single-node etcd cluster with a custom name:

`etcd --name {{my_etcd_cluster}}`

- 中文：使用自定义名称启动单节点 etcd 集群：

`etcd --name {{my_etcd_cluster}}`

- EN: Start a single-node etcd cluster with extensive metrics available at https://localhost:2379/debug/pprof/:

`etcd --enable-pprof --metrics extensive`

- 中文：启动单节点 etcd 集群，同时可以在这里看到大量监控指标 https://localhost:2379/debug/pprof/：

`etcd --enable-pprof --metrics extensive`
