# efibootmgr

## English introduction

> Manipulate the UEFI Boot Manager.
> More information: <https://manned.org/efibootmgr>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List the current settings then bootnums with their name:

`efibootmgr`

- EN (no matching Chinese example): List the filepaths:

`efibootmgr -v`

- EN (no matching Chinese example): Add UEFI Shell v2 as a boot option:

`sudo efibootmgr -c -d {{/dev/sda1}} -l {{\EFI\tools\Shell.efi}} -L "{{UEFI Shell}}"`

- EN (no matching Chinese example): Change the current boot order:

`sudo efibootmgr -o {{0002,0008,0001,0005}}`

- EN (no matching Chinese example): Delete a boot option:

`sudo efibootmgr -b {{0008}} --delete-bootnum`
