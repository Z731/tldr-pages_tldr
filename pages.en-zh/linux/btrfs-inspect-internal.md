# btrfs inspect-internal

## English introduction

> Query internal information of a btrfs filesystem.
> More information: <https://btrfs.readthedocs.io/en/latest/btrfs-inspect-internal.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print superblock's information:

`sudo btrfs inspect-internal dump-super {{path/to/partition}}`

- EN (no matching Chinese example): Print superblock's and all of its copies' information:

`sudo btrfs inspect-internal dump-super --all {{path/to/partition}}`

- EN (no matching Chinese example): Print filesystem's metadata information:

`sudo btrfs inspect-internal dump-tree {{path/to/partition}}`

- EN (no matching Chinese example): Print list of files in inode `n`-th:

`sudo btrfs inspect-internal inode-resolve {{n}} {{path/to/btrfs_mount}}`

- EN (no matching Chinese example): Print list of files at a given logical address:

`sudo btrfs inspect-internal logical-resolve {{logical_address}} {{path/to/btrfs_mount}}`

- EN (no matching Chinese example): Print stats of root, extent, csum and fs trees:

`sudo btrfs inspect-internal tree-stats {{path/to/partition}}`
