# nsenter

## English introduction

> Run a new command in a running process' namespace.
> Particularly useful for docker images or chroot jails.
> More information: <https://manned.org/nsenter>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run a specific command using the same namespaces as an existing process:

`nsenter --target {{pid}} --all {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Run a specific command in an existing process's network namespace:

`nsenter --target {{pid}} --net {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Run a specific command in an existing process's PID namespace:

`nsenter --target {{pid}} --pid {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Run a specific command in an existing process's IPC namespace:

`nsenter --target {{pid}} --ipc {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Run a specific command in an existing process's UTS, time, and IPC namespaces:

`nsenter --target {{pid}} --uts --time --ipc -- {{command}} {{command_arguments}}`

- EN (no matching Chinese example): Run a specific command in an existing process's namespace by referencing procfs:

`nsenter --pid=/proc/{{pid}}/pid/net -- {{command}} {{command_arguments}}`
