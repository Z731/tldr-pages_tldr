# virsh

## English introduction

> Manage virsh guest domains. (NOTE: 'guest_id' can be the id, name or UUID of the guest).
> Some subcommands such as `virsh list` have their own usage documentation.
> More information: <https://libvirt.org/virshcmdref.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Connect to a hypervisor session:

`virsh connect {{qemu:///system}}`

- EN (no matching Chinese example): List all domains:

`virsh list --all`

- EN (no matching Chinese example): Dump guest configuration file:

`virsh dumpxml {{guest_id}} > {{path/to/guest.xml}}`

- EN (no matching Chinese example): Create a guest from a configuration file:

`virsh create {{path/to/config_file.xml}}`

- EN (no matching Chinese example): Edit a guest's configuration file (editor can be changed with $EDITOR):

`virsh edit {{guest_id}}`

- EN (no matching Chinese example): Start/reboot/shutdown/suspend/resume a guest:

`virsh {{command}} {{guest_id}}`

- EN (no matching Chinese example): Save the current state of a guest to a file:

`virsh save {{guest_id}} {{filename}}`

- EN (no matching Chinese example): Delete a running guest:

`virsh destroy {{guest_id}} && virsh undefine {{guest_id}}`
