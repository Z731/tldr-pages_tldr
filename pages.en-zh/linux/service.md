# service

## English introduction

> Manage services by running init scripts.
> The full script path should be omitted (`/etc/init.d/` is assumed).
> More information: <https://manned.org/service>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List the name and status of all services:

`service --status-all`

- EN (no matching Chinese example): Start/Stop/Restart/Reload service (start/stop should always be available):

`service {{service_name}} {{start|stop|restart|reload}}`

- EN (no matching Chinese example): Do a full restart (runs script twice with start and stop):

`service {{service_name}} --full-restart`

- EN (no matching Chinese example): Show the current status of a service:

`service {{service_name}} status`
