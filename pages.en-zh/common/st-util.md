# st-util

## English introduction

> Run GDB (GNU Debugger) server to interact with STM32 ARM Cortex microcontoller.
> More information: <https://github.com/texane/stlink>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run GDB server on port 4500:

`st-util -p {{4500}}`

- EN (no matching Chinese example): Connect to GDB server:

`(gdb) target extended-remote {{localhost}}:{{4500}}`

- EN (no matching Chinese example): Write firmware to device:

`(gdb) load {{firmware.elf}}`
