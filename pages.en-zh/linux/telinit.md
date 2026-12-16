# telinit

## English introduction

> Change SysV runlevel.
> Since the concept SysV runlevels is obsolete the runlevel requests will be transparently translated into systemd unit activation requests.
> More information: <https://manned.org/telinit>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Power off the machine:

`telinit 0`

- EN (no matching Chinese example): Reboot the machine:

`telinit 6`

- EN (no matching Chinese example): Change SysV run level:

`telinit {{2|3|4|5}}`

- EN (no matching Chinese example): Change to rescue mode:

`telinit 1`

- EN (no matching Chinese example): Reload daemon configuration:

`telinit q`

- EN (no matching Chinese example): Do not send a wall message before reboot/power-off (6/0):

`telinit --no-wall {{value}}`
