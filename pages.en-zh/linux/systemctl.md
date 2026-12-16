# systemctl

## English introduction

> Control the systemd system and service manager.
> More information: <https://www.freedesktop.org/software/systemd/man/systemctl.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show all running services:

`systemctl status`

- EN (no matching Chinese example): List failed units:

`systemctl --failed`

- EN (no matching Chinese example): Start/Stop/Restart/Reload a service:

`systemctl {{start|stop|restart|reload}} {{unit}}`

- EN (no matching Chinese example): Show the status of a unit:

`systemctl status {{unit}}`

- EN (no matching Chinese example): Enable/Disable a unit to be started on bootup:

`systemctl {{enable|disable}} {{unit}}`

- EN (no matching Chinese example): Mask/Unmask a unit to prevent enablement and manual activation:

`systemctl {{mask|unmask}} {{unit}}`

- EN (no matching Chinese example): Reload systemd, scanning for new or changed units:

`systemctl daemon-reload`

- EN (no matching Chinese example): Check if a unit is enabled:

`systemctl is-enabled {{unit}}`
