# hcitool

## English introduction

> Monitor, configure connections, and send special commands to Bluetooth devices.
> More information: <https://manned.org/hcitool>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Scan for Bluetooth devices:

`hcitool scan`

- EN (no matching Chinese example): Output the name of a device, returning its MAC address:

`hcitool name {{bdaddr}}`

- EN (no matching Chinese example): Fetch information about a remote Bluetooth device:

`hcitool info {{bdaddr}}`

- EN (no matching Chinese example): Check the link quality to a Bluetooth device:

`hcitool lq {{bdaddr}}`

- EN (no matching Chinese example): Modify the transmit power level:

`hcitool tpl {{bdaddr}} {{0|1}}`

- EN (no matching Chinese example): Display the link policy:

`hcitool lp`

- EN (no matching Chinese example): Request authentication with a specific device:

`hcitool auth {{bdaddr}}`

- EN (no matching Chinese example): Display local devices:

`hcitool dev`
