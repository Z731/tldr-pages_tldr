# bootctl

## English introduction

> Control EFI firmware boot settings and manage boot loader.
> More information: <https://manned.org/bootctl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show information about the system firmware and the bootloaders:

`sudo bootctl status`

- EN (no matching Chinese example): Set a flag to boot into the system firmware on the next boot (similar to `sudo systemctl reboot --firmware-setup`):

`sudo bootctl reboot-to-firmware true`

- EN (no matching Chinese example): Specify the path to the EFI system partition (defaults to `/efi/`, `/boot/` or `/boot/efi`):

`sudo bootctl --esp-path={{/path/to/efi_system_partition/}}`

- EN (no matching Chinese example): Show all available bootloader entries:

`sudo bootctl list`

- EN (no matching Chinese example): Install `systemd-boot` into the EFI system partition:

`sudo bootctl install`

- EN (no matching Chinese example): Remove all installed versions of `systemd-boot` from the EFI system partition:

`sudo bootctl remove`
