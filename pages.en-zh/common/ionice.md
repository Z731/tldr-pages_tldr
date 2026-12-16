# ionice

## English introduction

> Get or set program I/O scheduling class and priority.
> Scheduling classes: 1 (realtime), 2 (best-effort), 3 (idle).
> Priority levels: 0 (the highest) - 7 (the lowest).
> More information: <https://manned.org/ionice>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Set I/O scheduling class of a running process:

`ionice -c {{scheduling_class}} -p {{pid}}`

- EN (no matching Chinese example): Run a command with custom I/O scheduling class and priority:

`ionice -c {{scheduling_class}} -n {{priority}} {{command}}`

- EN (no matching Chinese example): Print the I/O scheduling class and priority of a running process:

`ionice -p {{pid}}`
