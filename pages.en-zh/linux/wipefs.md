# wipefs

## English introduction

> Wipe filesystem, raid, or partition-table signatures from a device.
> More information: <https://manned.org/wipefs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display signatures for specified device:

`sudo wipefs {{/dev/sdX}}`

- EN (no matching Chinese example): Wipe all available signature types for a specific device with no recursion into partitions:

`sudo wipefs --all {{/dev/sdX}}`

- EN (no matching Chinese example): Wipe all available signature types for the device and partitions using a glob pattern:

`sudo wipefs --all {{/dev/sdX}}*`

- EN (no matching Chinese example): Perform dry run:

`sudo wipefs --all --no-act {{/dev/sdX}}`

- EN (no matching Chinese example): Force wipe, even if the filesystem is mounted:

`sudo wipefs --all --force {{/dev/sdX}}`
