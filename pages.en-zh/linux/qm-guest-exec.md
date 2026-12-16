# qm guest exec

## English introduction

> Execute a specific command via a guest agent.
> More information: <https://pve.proxmox.com/pve-docs/qm.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute a specific command via a guest agent:

`qm guest exec {{vm_id}} {{command}} {{arg1 arg2 ...}}`

- EN (no matching Chinese example): Execute a specific command via a guest agent asynchronously:

`qm guest exec {{vm_id}} {{arg1 arg2 ...}} --synchronous 0`

- EN (no matching Chinese example): Execute a specific command via a guest agent with a specified timeout of 10 seconds:

`qm guest exec {{vm_id}} {{arg1 arg2 ...}} --timeout {{10}}`

- EN (no matching Chinese example): Execute a specific command via a guest agent and forward input from STDIN until EOF to the guest agent:

`qm guest exec {{vm_id}} {{arg1 arg2 ...}} --pass-stdin 1`
