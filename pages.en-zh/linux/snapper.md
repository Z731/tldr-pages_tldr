# snapper

## English introduction

> Filesystem snapshot management tool.
> More information: <https://snapper.io/manpages/snapper.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List snapshot configs:

`snapper list-configs`

- EN (no matching Chinese example): Create snapper config:

`snapper -c {{config}} create-config {{path/to/directory}}`

- EN (no matching Chinese example): Create a snapshot with a description:

`snapper -c {{config}} create -d "{{snapshot_description}}"`

- EN (no matching Chinese example): List snapshots for a config:

`snapper -c {{config}} list`

- EN (no matching Chinese example): Delete a snapshot:

`snapper -c {{config}} delete {{snapshot_number}}`

- EN (no matching Chinese example): Delete a range of snapshots:

`snapper -c {{config}} delete {{snapshot_X}}-{{snapshot_Y}}`
