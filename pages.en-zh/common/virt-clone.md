# virt-clone

## English introduction

> Clone a libvirt virtual machine.
> More information: <https://manned.org/virt-clone>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Clone a virtual machine and automatically generate a new name, storage path, and MAC address:

`virt-clone --original {{vm_name}} --auto-clone`

- EN (no matching Chinese example): Clone a virtual machine and specify the new name, storage path, and MAC address:

`virt-clone --original {{vm_name}} --name {{new_vm_name}} --file {{path/to/new_storage}} --mac {{ff:ff:ff:ff:ff:ff|RANDOM}}`
