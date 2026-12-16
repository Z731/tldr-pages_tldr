# qm wait

## English introduction

> Wait until the virtual machine is stopped.
> More information: <https://pve.proxmox.com/pve-docs/qm.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Wait until the virtual machine is stopped:

`qm wait {{vm_id}}`

- EN (no matching Chinese example): Wait until the virtual machine is stopped with a 10 second timeout:

`qm wait --timeout {{10}} {{vm_id}}`

- EN (no matching Chinese example): Send a shutdown request, then wait until the virtual machine is stopped with a 10 second timeout:

`qm shutdown {{vm_id}} && qm wait --timeout {{10}} {{vm_id}}`
