# virsh pool-list

## English introduction

> List information about virtual machine storage pools.
> See also: `virsh`, `virsh-pool-autostart`, `virsh-pool-define-as`.
> More information: <https://manned.org/virsh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List the name, state, and whether autostart is enabled or disabled for active storage pools:

`virsh pool-list`

- EN (no matching Chinese example): List information for active and inactive or just inactive storage pools:

`virsh pool-list --{{all|inactive}}`

- EN (no matching Chinese example): List extended information about persistence, capacity, allocation, and available space for active storage pools:

`virsh pool-list --details`

- EN (no matching Chinese example): List information for active storage pools with either autostart enabled or disabled:

`virsh pool-list --{{autostart|no-autostart}}`

- EN (no matching Chinese example): List information for active storage pools that are either persistent or transient:

`virsh pool-list --{{persistent|transient}}`

- EN (no matching Chinese example): List the name and UUID of active storage pools:

`virsh pool-list --name --uuid`
