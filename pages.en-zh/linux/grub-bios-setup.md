# grub-bios-setup

## English introduction

> Set up a device to use GRUB with a BIOS configuration.
> You should use `grub-install` instead of `grub-bios-setup` in most cases.
> More information: <https://manned.org/grub-bios-setup.8>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Set up a device to boot with GRUB:

`grub-bios-setup {{/dev/sdX}}`

- EN (no matching Chinese example): Install even if problems are detected:

`grub-bios-setup --force {{/dev/sdX}}`

- EN (no matching Chinese example): Install GRUB in a specific directory:

`grub-bios-setup --directory={{/boot/grub}} {{/dev/sdX}}`
