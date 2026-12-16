# jmtpfs

## English introduction

> FUSE-based filesystem for accessing MTP devices.
> More information: <https://manned.org/jmtpfs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Mount an MTP device to a directory:

`jmtpfs {{path/to/directory}}`

- EN (no matching Chinese example): Set mount options:

`jmtpfs -o {{allow_other,auto_unmount}} {{path/to/directory}}`

- EN (no matching Chinese example): List available MTP devices:

`jmtpfs --listDevices`

- EN (no matching Chinese example): If multiple devices are present, mount a specific device:

`jmtpfs -device={{bus_id}},{{device_id}} {{path/to/directory}}`

- EN (no matching Chinese example): Unmount MTP device:

`fusermount -u {{path/to/directory}}`
