# rfkill

## English introduction

> Enable and disable wireless devices.
> More information: <https://manned.org/rfkill>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List devices:

`rfkill`

- EN (no matching Chinese example): Filter by columns:

`rfkill -o {{ID,TYPE,DEVICE}}`

- EN (no matching Chinese example): Block devices by type (e.g. bluetooth, wlan):

`rfkill block {{bluetooth}}`

- EN (no matching Chinese example): Unblock devices by type (e.g. bluetooth, wlan):

`rfkill unblock {{wlan}}`

- EN (no matching Chinese example): Output in JSON format:

`rfkill -J`
