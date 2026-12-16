# setserial

## English introduction

> Read and modify serial port information.
> More information: <https://manned.org/setserial>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print all information about a specific serial device:

`setserial -a {{/dev/cuaN}}`

- EN (no matching Chinese example): Print the configuration summary of a specific serial device (useful for printing during bootup process):

`setserial -b {{device}}`

- EN (no matching Chinese example): Set a specific configuration parameter to a device:

`sudo setserial {{device}} {{parameter}}`

- EN (no matching Chinese example): Print the configuration of a list of devices:

`setserial -g {{device1 device2 ...}}`
