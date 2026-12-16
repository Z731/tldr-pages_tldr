# ddcutil

## English introduction

> Control the settings of connected displays via DDC/CI.
> This command requires the kernel module `i2c-dev` to be loaded. See also: `modprobe`.
> More information: <https://www.ddcutil.com>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all compatible displays:

`ddcutil detect`

- EN (no matching Chinese example): Change the brightness (option 0x10) of display 1 to 50%:

`ddcutil --display {{1}} setvcp {{10}} {{50}}`

- EN (no matching Chinese example): Increase the contrast (option 0x12) of display 1 by 5%:

`ddcutil -d {{1}} setvcp {{12}} {{+}} {{5}}`

- EN (no matching Chinese example): Read the settings of display 1:

`ddcutil -d {{1}} getvcp {{ALL}}`
