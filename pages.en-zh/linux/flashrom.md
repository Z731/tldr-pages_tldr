# flashrom

## English introduction

> Read, write, verify and erase flash chips.
> More information: <https://manned.org/flashrom>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Probe the chip, ensuring the wiring is correct:

`flashrom --programmer {{programmer}}`

- EN (no matching Chinese example): Read flash and save it to a file:

`flashrom -p {{programmer}} --read {{path/to/file}}`

- EN (no matching Chinese example): Write a file to the flash:

`flashrom -p {{programmer}} --write {{path/to/file}}`

- EN (no matching Chinese example): Verify the flash against a file:

`flashrom -p {{programmer}} --verify {{path/to/file}}`

- EN (no matching Chinese example): Probe the chip using Raspberry Pi:

`flashrom -p {{linux_spi:dev=/dev/spidev0.0}}`
