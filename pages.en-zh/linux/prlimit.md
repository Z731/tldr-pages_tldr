# prlimit

## English introduction

> Get or set process resource soft and hard limits.
> Given a process ID and one or more resources, prlimit tries to retrieve and/or modify the limits.
> More information: <https://manned.org/prlimit>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display limit values for all current resources for the running parent process:

`prlimit`

- EN (no matching Chinese example): Display limit values for all current resources of a specified process:

`prlimit --pid {{pid number}}`

- EN (no matching Chinese example): Run a command with a custom number of open files limit:

`prlimit --nofile={{10}} {{command}}`
