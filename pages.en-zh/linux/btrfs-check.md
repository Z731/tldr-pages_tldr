# btrfs check

## English introduction

> Check or repair a btrfs filesystem.
> More information: <https://btrfs.readthedocs.io/en/latest/btrfs-check.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check a btrfs filesystem:

`sudo btrfs check {{path/to/partition}}`

- EN (no matching Chinese example): Check and repair a btrfs filesystem (dangerous):

`sudo btrfs check --repair {{path/to/partition}}`

- EN (no matching Chinese example): Show the progress of the check:

`sudo btrfs check --progress {{path/to/partition}}`

- EN (no matching Chinese example): Verify the checksum of each data block (if the filesystem is good):

`sudo btrfs check --check-data-csum {{path/to/partition}}`

- EN (no matching Chinese example): Use the `n`-th superblock (`n` can be 0, 1 or 2):

`sudo btrfs check --super {{n}} {{path/to/partition}}`

- EN (no matching Chinese example): Rebuild the checksum tree:

`sudo btrfs check --repair --init-csum-tree {{path/to/partition}}`

- EN (no matching Chinese example): Rebuild the extent tree:

`sudo btrfs check --repair --init-extent-tree {{path/to/partition}}`
