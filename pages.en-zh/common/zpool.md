# zpool

## English introduction

> Manage ZFS pools.
> More information: <https://manned.org/zpool>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show the configuration and status of all ZFS zpools:

`zpool status`

- EN (no matching Chinese example): Check a ZFS pool for errors (verifies the checksum of EVERY block). Very CPU and disk intensive:

`zpool scrub {{pool_name}}`

- EN (no matching Chinese example): List zpools available for import:

`zpool import`

- EN (no matching Chinese example): Import a zpool:

`zpool import {{pool_name}}`

- EN (no matching Chinese example): Export a zpool (unmount all filesystems):

`zpool export {{pool_name}}`

- EN (no matching Chinese example): Show the history of all pool operations:

`zpool history {{pool_name}}`

- EN (no matching Chinese example): Create a mirrored pool:

`zpool create {{pool_name}} mirror {{disk1}} {{disk2}} mirror {{disk3}} {{disk4}}`

- EN (no matching Chinese example): Add a cache (L2ARC) device to a zpool:

`zpool add {{pool_name}} cache {{cache_disk}}`
