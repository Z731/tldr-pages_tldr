# pueue restart

## English introduction

> Restart tasks.
> More information: <https://github.com/Nukesor/pueue>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Restart a specific task:

`pueue restart {{task_id}}`

- EN (no matching Chinese example): Restart multiple tasks at once, and start them immediately (do not enqueue):

`pueue restart --start-immediately {{task_id}} {{task_id}}`

- EN (no matching Chinese example): Restart a specific task from a different path:

`pueue restart --edit-path {{task_id}}`

- EN (no matching Chinese example): Edit a command before restarting:

`pueue restart --edit {{task_id}}`

- EN (no matching Chinese example): Restart a task in-place (without enqueuing as a separate task):

`pueue restart --in-place {{task_id}}`

- EN (no matching Chinese example): Restart all failed tasks and stash them:

`pueue restart --all-failed --stashed`
