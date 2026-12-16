# VBoxManage

## English introduction

> Command-line interface to VirtualBox.
> Includes all the functionality of the GUI and more.
> More information: <https://www.virtualbox.org/manual/ch08.html#vboxmanage-intro>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all VirtualBox virtual machines:

`VBoxManage list vms`

- EN (no matching Chinese example): Show information about a particular virtual machine:

`VBoxManage showvminfo {{name|uuid}}`

- EN (no matching Chinese example): Start a virtual machine:

`VBoxManage startvm {{name|uuid}}`

- EN (no matching Chinese example): Start a virtual machine in headless mode:

`VBoxManage startvm {{name|uuid}} --type headless`

- EN (no matching Chinese example): Shutdown the virtual machine and save its current state:

`VBoxManage controlvm {{name|uuid}} savestate`

- EN (no matching Chinese example): Shutdown down the virtual machine without saving its state:

`VBoxManage controlvm {{name|uuid}} poweroff`

- EN (no matching Chinese example): Update VBox extension packs:

`VBoxManage extpack install --replace {{VboxExtensionPackFileName}}`
