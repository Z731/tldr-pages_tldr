# virsh-undefine

## English introduction

> Delete a virtual machine.
> More information: <https://manned.org/virsh>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Delete only the virtual machine configuration file:

`virsh undefine --domain {{vm_name}}`

- EN (no matching Chinese example): Delete the configuration file and all associated storage volumes:

`virsh undefine --domain {{vm_name}} --remove-all-storage`

- EN (no matching Chinese example): Delete the configuration file and the specified storage volumes using the target name or the source name (as obtained from the `virsh domblklist` command):

`virsh undefine --domain {{vm_name}} --storage {{sda,path/to/source}}`
