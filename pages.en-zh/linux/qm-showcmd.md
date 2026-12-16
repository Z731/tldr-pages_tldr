# qm showcmd

## English introduction

> Show command line which is used to start the VM (debug info).
> More information: <https://pve.proxmox.com/pve-docs/qm.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show command line for a specific virtual machine:

`qm showcmd {{vm_id}}`

- EN (no matching Chinese example): Put each option on a new line to enhance human readability:

`qm showcmd --pretty {{true}} {{vm_id}}`

- EN (no matching Chinese example): Fetch config values from a specific snapshot:

`qm showcmd --snapshot {{string}} {{vm_id}}`
