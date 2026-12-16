# mkinitcpio

## English introduction

> Generates initial ramdisk environments for booting the Linux kernel based on the specified preset(s).
> More information: <https://man.archlinux.org/man/mkinitcpio.8>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Perform a dry run (print what would be done without actually doing it):

`mkinitcpio`

- EN (no matching Chinese example): Generate a ramdisk environment based on the `linux` preset:

`mkinitcpio --preset {{linux}}`

- EN (no matching Chinese example): Generate a ramdisk environment based on the `linux-lts` preset:

`mkinitcpio --preset {{linux-lts}}`

- EN (no matching Chinese example): Generate ramdisk environments based on all existing presets (used to regenerate all the initramfs images after a change in `/etc/mkinitcpio.conf`):

`mkinitcpio --allpresets`

- EN (no matching Chinese example): Generate an initramfs image using an alternative configuration file:

`mkinitcpio --config {{path/to/mkinitcpio.conf}} --generate {{path/to/initramfs.img}}`

- EN (no matching Chinese example): Generate an initramfs image for a kernel other than the one currently running (the installed kernel releases can be found in `/usr/lib/modules/`):

`mkinitcpio --kernel {{kernel_version}} --generate {{path/to/initramfs.img}}`

- EN (no matching Chinese example): List all available hooks:

`mkinitcpio --listhooks`

- EN (no matching Chinese example): Display help for a specific hook:

`mkinitcpio --hookhelp {{hook_name}}`
