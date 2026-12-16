# tart

## English introduction

> Build, run and manage macOS and Linux virtual machines (VMs) on Apple Silicon.
> More information: <https://github.com/cirruslabs/tart>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Pull a remote VM image:

`tart pull {{acme.io/org/name:tag}}`

- EN (no matching Chinese example): Clone a VM from a local or remote image source:

`tart clone {{source-vm}} {{vm-name}}`

- EN (no matching Chinese example): Create a new Mac VM from a specific ipsw file:

`tart create --from-ipsw={{latest|path/to/file.ipsw}} {{vm-name}}`

- EN (no matching Chinese example): Run an existing VM:

`tart run {{vm-name}}`

- EN (no matching Chinese example): Run an existing VM with a specific mounted directory:

`tart run --dir={{path/to/directory}}:{{/path/to/local_directory}} {{vm-name}}`

- EN (no matching Chinese example): List VMs:

`tart list`

- EN (no matching Chinese example): Get IP address of a running VM:

`tart ip {{vm-name}}`

- EN (no matching Chinese example): Change a VM's display resolution:

`tart set {{vm-name}} --display {{width}}x{{height}}`
