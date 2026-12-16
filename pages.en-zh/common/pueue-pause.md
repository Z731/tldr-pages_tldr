# pueue pause

## English introduction

> Pause running tasks or groups.
> See also: `pueue start`.
> More information: <https://github.com/Nukesor/pueue>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Pause all tasks in the default group:

`pueue pause`

- EN (no matching Chinese example): Pause a running task:

`pueue pause {{task_id}}`

- EN (no matching Chinese example): Pause a running task and stop all its direct children:

`pueue pause --children {{task_id}}`

- EN (no matching Chinese example): Pause all tasks in a group and prevent it from starting new tasks:

`pueue pause --group {{group_name}}`

- EN (no matching Chinese example): Pause all tasks and prevent all groups from starting new tasks:

`pueue pause --all`
