# procs

## English introduction

> Display information about the active processes.
> More information: <https://github.com/dalance/procs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all processes showing the PID, user, CPU usage, memory usage, and the command which started them:

`procs`

- EN (no matching Chinese example): List information about processes, if the commands which started them contain `zsh`:

`procs {{zsh}}`

- EN (no matching Chinese example): List information about all processes sorted by CPU time in [a]scending or [d]escending order:

`procs {{--sorta|--sortd}} cpu`

- EN (no matching Chinese example): List information about processes with either a PID, command, or user containing `41` or `firefox`:

`procs --or {{PID|command|user}} {{41}} {{firefox}}`

- EN (no matching Chinese example): List information about processes with both PID `41` and a command or user containing `zsh`:

`procs --and {{41}} {{zsh}}`
