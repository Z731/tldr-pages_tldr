# mkfs.exfat

## English introduction

> Creates an exfat filesystem inside a partition.
> More information: <https://manned.org/mkfs.exfat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create an exfat filesystem inside partition 1 on device b (`sdb1`):

`mkfs.exfat {{/dev/sdb1}}`

- EN (no matching Chinese example): Create filesystem with a volume-name:

`mkfs.exfat -n {{volume_name}} {{/dev/sdb1}}`

- EN (no matching Chinese example): Create filesystem with a volume-id:

`mkfs.exfat -i {{volume_id}} {{/dev/sdb1}}`
