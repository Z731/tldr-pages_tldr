# qm delsnapshot

## English introduction

> Delete virtual machine snapshots.
> More information: <https://pve.proxmox.com/pve-docs/qm.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Delete a snapshot:

`qm delsnapshot {{vm_id}} {{snapshot_name}}`

- EN (no matching Chinese example): Delete a snapshot from a configuration file (even if removing the disk snapshot fails):

`qm delsnapshot {{vm_id}} {{snapshot_name}} --force 1`
