# timedatectl

## English introduction

> Control the system time and date.
> More information: <https://manned.org/timedatectl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check the current system clock time:

`timedatectl`

- EN (no matching Chinese example): Set the local time of the system clock directly:

`timedatectl set-time "{{yyyy-MM-dd hh:mm:ss}}"`

- EN (no matching Chinese example): List available timezones:

`timedatectl list-timezones`

- EN (no matching Chinese example): Set the system timezone:

`timedatectl set-timezone {{timezone}}`

- EN (no matching Chinese example): Enable Network Time Protocol (NTP) synchronization:

`timedatectl set-ntp on`

- EN (no matching Chinese example): Change the hardware clock time standard to localtime:

`timedatectl set-local-rtc 1`
