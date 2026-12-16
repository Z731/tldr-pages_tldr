# mkfs.fat

## English introduction

> Creates an MS-DOS filesystem inside a partition.
> More information: <https://manned.org/mkfs.fat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a fat filesystem inside partition 1 on device b (`sdb1`):

`mkfs.fat {{/dev/sdb1}}`

- EN (no matching Chinese example): Create filesystem with a volume-name:

`mkfs.fat -n {{volume_name}} {{/dev/sdb1}}`

- EN (no matching Chinese example): Create filesystem with a volume-id:

`mkfs.fat -i {{volume_id}} {{/dev/sdb1}}`

- EN (no matching Chinese example): Use 5 instead of 2 file allocation tables:

`mkfs.fat -f 5 {{/dev/sdb1}}`
