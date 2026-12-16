# vgscan

## English introduction

> Scan for volume groups on all supported Logical Volume Manager (LVM) block devices.
> See also `lvm`, `vgchange`.
> More information: <https://manned.org/vgscan>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Scan for volume groups and print information about each group found:

`sudo vgscan`

- EN (no matching Chinese example): Scan for volume groups and add the special files in `/dev`, if they don't already exist, needed to access the logical volumes in the found groups:

`sudo vgscan --mknodes`
