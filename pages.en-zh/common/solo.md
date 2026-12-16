# solo

## English introduction

> Interact with Solo hardware security keys.
> More information: <https://github.com/solokeys/solo-python>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List connected Solos:

`solo ls`

- EN (no matching Chinese example): Update the currently connected Solo's firmware to the latest version:

`solo key update`

- EN (no matching Chinese example): Blink the LED of a specific Solo:

`solo key wink --serial {{serial_number}}`

- EN (no matching Chinese example): Generate random bytes using the currently connected Solo's secure random number generator:

`solo key rng raw`

- EN (no matching Chinese example): Monitor the serial output of a Solo:

`solo monitor {{path/to/serial_port}}`
