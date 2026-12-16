# etcdctl

## English introduction

> CLI interface for interacting with etcd, a highly-available key-value pair store.
> More information: <https://etcd.io/docs/latest/dev-guide/interacting_v3/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the value associated with a specified key:

`etcdctl get {{my/key}}`

- EN (no matching Chinese example): Store a key-value pair:

`etcdctl put {{my/key}} {{my_value}}`

- EN (no matching Chinese example): Delete a key-value pair:

`etcdctl del {{my/key}}`

- EN (no matching Chinese example): Store a key-value pair, reading the value from a file:

`etcdctl put {{my/file}} < {{path/to/file.txt}}`

- EN (no matching Chinese example): Save a snapshot of the etcd keystore:

`etcdctl snapshot save {{path/to/snapshot.db}}`

- EN (no matching Chinese example): Restore a snapshot of an etcd keystore (restart the etcd server afterwards):

`etcdctl snapshot restore {{path/to/snapshot.db}}`

- EN (no matching Chinese example): Add a user:

`etcdctl user add {{my_user}}`

- EN (no matching Chinese example): Watch a key for changes:

`etcdctl watch {{my/key}}`
