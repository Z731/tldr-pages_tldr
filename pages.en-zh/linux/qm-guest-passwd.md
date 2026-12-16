# qm guest passwd

## English introduction

> Set the password for a specific user on QEMU/KVM Virtual Machine Manager.
> More information: <https://pve.proxmox.com/pve-docs/qm.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Set a password for a specific user in a virtual machine interactively:

`qm guest passwd {{vm_id}} {{username}}`

- EN (no matching Chinese example): Set an already hashed password for a specific user in a virtual machine interactively:

`qm guest passwd {{vm_id}} {{username}} --crypted 1`
