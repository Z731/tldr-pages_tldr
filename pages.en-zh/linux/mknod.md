# mknod

## English introduction

> Create block or character device special files.
> More information: <https://www.gnu.org/software/coreutils/mknod>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a block device:

`sudo mknod {{path/to/device_file}} b {{major_device_number}} {{minor_device_number}}`

- EN (no matching Chinese example): Create a character device:

`sudo mknod {{path/to/device_file}} c {{major_device_number}} {{minor_device_number}}`

- EN (no matching Chinese example): Create a FIFO (queue) device:

`sudo mknod {{path/to/device_file}} p`

- EN (no matching Chinese example): Create a device file with default SELinux security context:

`sudo mknod -Z {{path/to/device_file}} {{type}} {{major_device_number}} {{minor_device_number}}`
