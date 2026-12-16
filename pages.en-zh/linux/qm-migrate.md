# qm migrate

## English introduction

> Migrate a virtual machine.
> Used to create a new migration task.
> More information: <https://pve.proxmox.com/pve-docs/qm.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Migrate a specific virtual machine:

`qm migrate {{vm_id}} {{target}}`

- EN (no matching Chinese example): Override the current I/O bandwidth limit with 10 KiB/s:

`qm migrate {{vm_id}} {{target}} --bwlimit 10`

- EN (no matching Chinese example): Allow migration of virtual machines using local devices (root only):

`qm migrate {{vm_id}} {{target}} --force true`

- EN (no matching Chinese example): Use online/live migration if a virtual machine is running:

`qm migrate {{vm_id}} {{target}} --online true`

- EN (no matching Chinese example): Enable live storage migration for local disks:

`qm migrate {{vm_id}} {{target}} --with-local-disks true`
