# losetup

## English introduction

> Set up and control loop devices.
> More information: <https://manned.org/losetup>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List loop devices with detailed info:

`losetup -a`

- EN (no matching Chinese example): Attach a file to a given loop device:

`sudo losetup /dev/{{loop}} /{{path/to/file}}`

- EN (no matching Chinese example): Attach a file to a new free loop device and scan the device for partitions:

`sudo losetup --show --partscan -f /{{path/to/file}}`

- EN (no matching Chinese example): Attach a file to a read-only loop device:

`sudo losetup --read-only /dev/{{loop}} /{{path/to/file}}`

- EN (no matching Chinese example): Detach all loop devices:

`sudo losetup -D`

- EN (no matching Chinese example): Detach a given loop device:

`sudo losetup -d /dev/{{loop}}`
