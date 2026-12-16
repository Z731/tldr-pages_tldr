# qm snapshot

## English introduction

> Create virtual machine snapshots.
> More information: <https://pve.proxmox.com/pve-docs/qm.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a snapshot of a specific virtual machine:

`qm snapshot {{vm_id}} {{snapshot_name}}`

- EN (no matching Chinese example): Create a snapshot with a specific description:

`qm snapshot {{vm_id}} {{snapshot_name}} --description {{description}}`

- EN (no matching Chinese example): Create a snapshot including the vmstate:

`qm snapshot {{vm_id}} {{snapshot_name}} --description {{description}} --vmstate 1`
