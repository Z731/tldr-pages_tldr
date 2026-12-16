# virsh-connect

## English introduction

> Connect to a virtual machine hypervisor.
> See also: `virsh`.
> More information: <https://manned.org/virsh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to the default hypervisor:

`virsh connect`

- EN (no matching Chinese example): Connect as root to the local QEMU/KVM hypervisor:

`virsh connect qemu:///system`

- EN (no matching Chinese example): Launch a new instance of the hypervisor and connect to it as the local user:

`virsh connect qemu:///session`

- EN (no matching Chinese example): Connect as root to a remote hypervisor using ssh:

`virsh connect qemu+ssh://{{user_name@host_name}}/system`
