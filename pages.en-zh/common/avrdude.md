# avrdude

## English introduction

> Driver program for Atmel AVR microcontrollers programming.
> More information: <https://www.nongnu.org/avrdude/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Read AVR microcontroller:

`avrdude -p {{AVR_device}} -c {{programmer}} -U flash:r:{{file.hex}}:i`

- EN (no matching Chinese example): Write AVR microcontroller:

`avrdude -p {{AVR_device}} -c {{programmer}} -U flash:w:{{file.hex}}`

- EN (no matching Chinese example): List available AVR devices:

`avrdude -p \?`

- EN (no matching Chinese example): List available AVR programmers:

`avrdude -c \?`
