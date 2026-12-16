# zfs

## English introduction

> Manage ZFS filesystems.
> More information: <https://manned.org/zfs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all available zfs filesystems:

`zfs list`

- EN (no matching Chinese example): Create a new ZFS filesystem:

`zfs create {{pool_name/filesystem_name}}`

- EN (no matching Chinese example): Delete a ZFS filesystem:

`zfs destroy {{pool_name/filesystem_name}}`

- EN (no matching Chinese example): Create a Snapshot of a ZFS filesystem:

`zfs snapshot {{pool_name/filesystem_name}}@{{snapshot_name}}`

- EN (no matching Chinese example): Enable compression on a filesystem:

`zfs set compression=on {{pool_name/filesystem_name}}`

- EN (no matching Chinese example): Change mountpoint for a filesystem:

`zfs set mountpoint={{/my/mount/path}} {{pool_name/filesystem_name}}`
