# lsblk

## English introduction

> Lists information about devices.
> More information: <https://manned.org/lsblk>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all storage devices in a tree-like format:

`lsblk`

- EN (no matching Chinese example): Also list empty devices:

`lsblk -a`

- EN (no matching Chinese example): Print the SIZE column in bytes rather than in a human-readable format:

`lsblk -b`

- EN (no matching Chinese example): Output info about filesystems:

`lsblk -f`

- EN (no matching Chinese example): Use ASCII characters for tree formatting:

`lsblk -i`

- EN (no matching Chinese example): Output info about block-device topology:

`lsblk -t`

- EN (no matching Chinese example): Exclude the devices specified by the comma-separated list of major device numbers:

`lsblk -e {{1,7}}`

- EN (no matching Chinese example): Display a customized summary using a comma-separated list of columns:

`lsblk --output {{NAME}},{{SERIAL}},{{MODEL}},{{TRAN}},{{TYPE}},{{SIZE}},{{FSTYPE}},{{MOUNTPOINT}}`
