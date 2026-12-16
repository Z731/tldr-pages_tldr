# qm destroy

## English introduction

> Destroy a virtual machine in QEMU/KVM Virtual Machine Manager.
> More information: <https://pve.proxmox.com/pve-docs/qm.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Destroy a specific virtual machine:

`qm destroy {{vm_id}}`

- EN (no matching Chinese example): Destroy all disks that are not explicitly referenced in a specific virtual machine's configuration:

`qm destroy {{vm_id}} --destroy-unreferenced-disks`

- EN (no matching Chinese example): Destroy a virtual machine and remove from all locations (inventory, backup jobs, high availability managers, etc.):

`qm destroy {{vm_id}} --purge`

- EN (no matching Chinese example): Destroy a specific virtual machine ignoring locks and forcing destroy:

`sudo qm destroy {{vm_id}} --skiplock`
