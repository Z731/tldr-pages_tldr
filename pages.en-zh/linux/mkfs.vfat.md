# mkfs.vfat

## English introduction

> Creates an MS-DOS filesystem inside a partition.
> More information: <https://manned.org/mkfs.vfat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a vfat filesystem inside partition 1 on device b (`sdb1`):

`mkfs.vfat {{/dev/sdb1}}`

- EN (no matching Chinese example): Create filesystem with a volume-name:

`mkfs.vfat -n {{volume_name}} {{/dev/sdb1}}`

- EN (no matching Chinese example): Create filesystem with a volume-id:

`mkfs.vfat -i {{volume_id}} {{/dev/sdb1}}`

- EN (no matching Chinese example): Use 5 instead of 2 file allocation tables:

`mkfs.vfat -f 5 {{/dev/sdb1}}`
