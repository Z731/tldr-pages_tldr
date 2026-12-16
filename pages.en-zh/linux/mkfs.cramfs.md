# mkfs.cramfs

## English introduction

> Creates a ROM filesystem inside a partition.
> More information: <https://manned.org/mkfs.cramfs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a ROM filesystem inside partition 1 on device b (`sdb1`):

`mkfs.cramfs {{/dev/sdb1}}`

- EN (no matching Chinese example): Create a ROM filesystem with a volume-name:

`mkfs.cramfs -n {{volume_name}} {{/dev/sdb1}}`
