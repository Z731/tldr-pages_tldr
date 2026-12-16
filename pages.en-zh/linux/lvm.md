# lvm

## English introduction

> Manage physical volumes, volume groups, and logical volumes using the Logical Volume Manager (LVM) interactive shell.
> More information: <https://man7.org/linux/man-pages/man8/lvm.8.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Start the Logical Volume Manager interactive shell:

`sudo lvm`

- EN (no matching Chinese example): List the Logical Volume Manager commands:

`sudo lvm help`

- EN (no matching Chinese example): Initialize a drive or partition to be used as a physical volume:

`sudo lvm pvcreate {{/dev/sdXY}}`

- EN (no matching Chinese example): Display information about physical volumes:

`sudo lvm pvdisplay`

- EN (no matching Chinese example): Create a volume group called vg1 from the physical volume on `/dev/sdXY`:

`sudo lvm vgcreate {{vg1}} {{/dev/sdXY}}`

- EN (no matching Chinese example): Display information about volume groups:

`sudo lvm vgdisplay`

- EN (no matching Chinese example): Create a logical volume with size 10G from volume group vg1:

`sudo lvm lvcreate -L {{10G}} {{vg1}}`

- EN (no matching Chinese example): Display information about logical volumes:

`sudo lvm lvdisplay`
