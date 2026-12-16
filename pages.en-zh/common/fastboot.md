# fastboot

## English introduction

> Communicate with connected Android devices when in bootloader mode (the one place `adb` doesn't work).
> More information: <https://cs.android.com/android/platform/superproject/+/master:system/core/fastboot>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Unlock the bootloader:

`fastboot oem unlock`

- EN (no matching Chinese example): Relock the bootloader:

`fastboot oem lock`

- EN (no matching Chinese example): Reboot the device from fastboot mode into fastboot mode again:

`fastboot reboot bootloader`

- EN (no matching Chinese example): Flash a given image:

`fastboot flash {{file.img}}`

- EN (no matching Chinese example): Flash a custom recovery image:

`fastboot flash recovery {{file.img}}`

- EN (no matching Chinese example): Display connected devices:

`fastboot devices`

- EN (no matching Chinese example): Display all information of a device:

`fastboot getvar all`
