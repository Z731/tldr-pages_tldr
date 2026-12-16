# qm sendkey

## English introduction

> Send QEMU monitor encoding key event to a virtual machine.
> More information: <https://pve.proxmox.com/pve-docs/qm.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Send the specified key event to a specific virtual machine:

`qm sendkey {{vm_id}} {{key}}`

- EN (no matching Chinese example): Allow root user to send key event and ignore locks:

`qm sendkey --skiplock {{true}} {{vm_id}} {{key}}`
