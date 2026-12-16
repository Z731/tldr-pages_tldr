# devfsadm

## English introduction

> Administration command for `/dev`. Maintains the `/dev` namespace.
> More information: <https://www.unix.com/man-page/sunos/1m/devfsadm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Scan for new disks:

`devfsadm -c disk`

- EN (no matching Chinese example): Cleanup any dangling /dev links and scan for new device:

`devfsadm -C -v`

- EN (no matching Chinese example): Dry-run - output what would be changed but make no modifications:

`devfsadm -C -v -n`
