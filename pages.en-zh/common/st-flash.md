# st-flash

## English introduction

> Flash binary files to STM32 ARM Cortex microcontrollers.
> More information: <https://github.com/texane/stlink>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Read 4096 bytes from the device starting from 0x8000000:

`st-flash read {{firmware}}.bin {{0x8000000}} {{4096}}`

- EN (no matching Chinese example): Write firmware to device starting from 0x8000000:

`st-flash write {{firmware}}.bin {{0x8000000}}`

- EN (no matching Chinese example): Erase firmware from device:

`st-flash erase`
