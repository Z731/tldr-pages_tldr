# virsh-list

## English introduction

> List the ID, name, and state of virtual machines.
> See also: `virsh`.
> More information: <https://manned.org/virsh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List information about running virtual machines:

`virsh list`

- EN (no matching Chinese example): List information about virtual machines regardless of state:

`virsh list --all`

- EN (no matching Chinese example): List information about virtual machines with autostart either enabled or disabled:

`virsh list --all --{{autostart|no-autostart}}`

- EN (no matching Chinese example): List information about virtual machines either with or without snapshots:

`virsh list --all --{{with-snapshot|without-snapshot}}`
