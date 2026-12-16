# pueue kill

## English introduction

> Kill running tasks or whole groups.
> More information: <https://github.com/Nukesor/pueue>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Kill all tasks in the default group:

`pueue kill`

- EN (no matching Chinese example): Kill a specific task:

`pueue kill {{task_id}}`

- EN (no matching Chinese example): Kill a task and terminate all its child processes:

`pueue kill --children {{task_id}}`

- EN (no matching Chinese example): Kill all tasks in a group and pause the group:

`pueue kill --group {{group_name}}`

- EN (no matching Chinese example): Kill all tasks across all groups and pause all groups:

`pueue kill --all`
