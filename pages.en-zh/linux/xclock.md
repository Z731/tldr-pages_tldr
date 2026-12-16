# xclock

## English introduction

> Display the time in analog or digital form.
> More information: <https://manned.org/xclock>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display an analog clock:

`xclock`

- EN (no matching Chinese example): Display a 24-hour digital clock with the hour and minute fields only:

`xclock -digital -brief`

- EN (no matching Chinese example): Display a digital clock using an strftime format string (see strftime(3)):

`xclock -digital -strftime {{format}}`

- EN (no matching Chinese example): Display a 24-hour digital clock with the hour, minute and second fields that updates every second:

`xclock -digital -strftime '%H:%M:%S' -update 1`

- EN (no matching Chinese example): Display a 12-hour digital clock with the hour and minute fields only:

`xclock -digital -twelve -brief`
