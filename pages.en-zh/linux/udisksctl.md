# udisksctl

## English introduction

> A command-line program used to interact with the udisksd daemon process.
> More information: <https://storaged.org/doc/udisks2-api/latest/udisksctl.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show high-level information about disk drives and block devices:

`udisksctl status`

- EN (no matching Chinese example): Show detailed information about a device:

`udisksctl info --block-device {{/dev/sdX}}`

- EN (no matching Chinese example): Show detailed information about a device partition:

`udisksctl info --block-device {{/dev/sdXN}}`

- EN (no matching Chinese example): Mount a device partition and prints the mount point:

`udisksctl mount --block-device {{/dev/sdXN}}`

- EN (no matching Chinese example): Unmount a device partition:

`udisksctl unmount --block-device {{/dev/sdXN}}`

- EN (no matching Chinese example): Monitor the daemon for events:

`udisksctl monitor`
