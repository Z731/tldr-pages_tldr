# ceph

## English introduction

> A unified storage system.
> More information: <https://ceph.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check cluster health status:

`ceph status`

- EN (no matching Chinese example): Check cluster usage stats:

`ceph df`

- EN (no matching Chinese example): Get the statistics for the placement groups in a cluster:

`ceph pg dump --format {{plain}}`

- EN (no matching Chinese example): Create a storage pool:

`ceph osd pool create {{pool_name}} {{page_number}}`

- EN (no matching Chinese example): Delete a storage pool:

`ceph osd pool delete {{pool_name}}`

- EN (no matching Chinese example): Rename a storage pool:

`ceph osd pool rename {{current_name}} {{new_name}}`

- EN (no matching Chinese example): Self-repair pool storage:

`ceph pg repair {{pool_name}}`
