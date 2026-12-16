# radeontop

## English introduction

> Show utilization of AMD GPUs.
> May require root privileges depending on your system.
> More information: <https://github.com/clbr/radeontop>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show the utilization of the default AMD GPU:

`radeontop`

- EN (no matching Chinese example): Enable colored output:

`radeontop --color`

- EN (no matching Chinese example): Select a specific GPU (the bus number is the first number in the output of `lspci`):

`radeontop --bus {{bus_number}}`

- EN (no matching Chinese example): Specify the display refresh rate (higher means more GPU overhead):

`radeontop --ticks {{samples_per_second}}`
