# systemd-analyze

## English introduction

> Analyze and debug system manager.
> Show timing details about the boot process of units (services, mount points, devices, sockets).
> More information: <https://manned.org/systemd-analyze>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List time of each unit to start up:

`systemd-analyze blame`

- EN (no matching Chinese example): Print a tree of the time-critical chain of units:

`systemd-analyze critical-chain`

- EN (no matching Chinese example): Create an SVG file showing when each system service started, highlighting the time that they spent on initialization:

`systemd-analyze plot > {{path/to/file.svg}}`

- EN (no matching Chinese example): Plot a dependency graph and convert it to an SVG file:

`systemd-analyze dot | dot -T{{svg}} > {{path/to/file.svg}}`

- EN (no matching Chinese example): Show security scores of running units:

`systemd-analyze security`
