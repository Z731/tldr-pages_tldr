# partx

## English introduction

> Parse a partition table and tell the kernel about it.
> More information: <https://man7.org/linux/man-pages/man8/partx.8.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List the partitions on a block device or disk image:

`sudo partx --list {{path/to/device_or_disk_image}}`

- EN (no matching Chinese example): Add all the partitions found in a given block device to the kernel:

`sudo partx --add --verbose {{path/to/device_or_disk_image}}`

- EN (no matching Chinese example): Delete all the partitions found from the kernel (does not alter partitions on disk):

`sudo partx --delete {{path/to/device_or_disk_image}}`
