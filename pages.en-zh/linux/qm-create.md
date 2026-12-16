# qm create

## English introduction

> Create or restore a virtual machine on QEMU/KVM Virtual Machine Manager.
> More information: <https://pve.proxmox.com/pve-docs/qm.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a virtual machine:

`qm create {{100}}`

- EN (no matching Chinese example): Automatically start the machine after creation:

`qm create {{100}} --start 1`

- EN (no matching Chinese example): Specify the type of operating system on the machine:

`qm create {{100}} --ostype {{win10}}`

- EN (no matching Chinese example): Replace an existing machine (requires archiving it):

`qm create {{100}} --archive {{path/to/backup_file.tar}} --force 1`

- EN (no matching Chinese example): Specify a script that is executed automatically depending on the state of the virtual machine:

`qm create {{100}} --hookscript {{path/to/script.pl}}`
