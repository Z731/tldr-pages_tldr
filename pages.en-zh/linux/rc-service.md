# rc-service

## English introduction

> Locate and run OpenRC services with arguments.
> See also `openrc`.
> More information: <https://manned.org/rc-service>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show a service's status:

`rc-service {{service_name}} status`

- EN (no matching Chinese example): Start a service:

`sudo rc-service {{service_name}} start`

- EN (no matching Chinese example): Stop a service:

`sudo rc-service {{service_name}} stop`

- EN (no matching Chinese example): Restart a service:

`sudo rc-service {{service_name}} restart`

- EN (no matching Chinese example): Simulate running a service's custom command:

`sudo rc-service --dry-run {{service_name}} {{command_name}}`

- EN (no matching Chinese example): Actually run a service's custom command:

`sudo rc-service {{service_name}} {{command_name}}`

- EN (no matching Chinese example): Resolve the location of a service definition on disk:

`sudo rc-service --resolve {{service_name}}`
