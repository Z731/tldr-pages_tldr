# vgchange

## English introduction

> Change the attributes of a Logical Volume Manager (LVM) volume group.
> See also: `lvm`.
> More information: <https://manned.org/vgchange>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Change the activation status of logical volumes in all volume groups:

`sudo vgchange --activate {{y|n}}`

- EN (no matching Chinese example): Change the activation status of logical volumes in the specified volume group (determine with `vgscan`):

`sudo vgchange --activate {{y|n}} {{volume_group}}}`
