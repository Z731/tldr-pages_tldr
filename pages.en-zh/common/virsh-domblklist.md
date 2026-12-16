# virsh-domblklist

## English introduction

> List information about block devices associated with a virtual machine.
> See also: `virsh`.
> More information: <https://manned.org/virsh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List the target name and source path of the block devices:

`virsh domblklist --domain {{vm_name}}`

- EN (no matching Chinese example): List the disk type and device value as well as the target name and source path:

`virsh domblklist --domain {{vm_name}} --details`
