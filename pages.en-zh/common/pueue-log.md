# pueue log

## English introduction

> Display the log output of 1 or more tasks.
> See also: `pueue status`.
> More information: <https://github.com/Nukesor/pueue>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show the last few lines of output from all tasks:

`pueue log`

- EN (no matching Chinese example): Show the full output of a task:

`pueue log {{task_id}}`

- EN (no matching Chinese example): Show the last few lines of output from several tasks:

`pueue log {{task_id}} {{task_id}}`

- EN (no matching Chinese example): Print a specific number of lines from the tail of output:

`pueue log --lines {{number_of_lines}} {{task_id}}`
