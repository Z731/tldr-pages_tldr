# pueue enqueue

## English introduction

> Enqueue stashed tasks.
> See also: `pueue stash`.
> More information: <https://github.com/Nukesor/pueue>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Enqueue multiple stashed tasks at once:

`pueue enqueue {{task_id}} {{task_id}}`

- EN (no matching Chinese example): Enqueue a stashed task after 60 seconds:

`pueue enqueue --delay {{60}} {{task_id}}`

- EN (no matching Chinese example): Enqueue a stashed task next Wednesday:

`pueue enqueue --delay {{wednesday}} {{task_id}}`

- EN (no matching Chinese example): Enqueue a stashed task after four months:

`pueue enqueue --delay "4 months" {{task_id}}`

- EN (no matching Chinese example): Enqueue a stashed task on 2021-02-19:

`pueue enqueue --delay {{2021-02-19}} {{task_id}}`

- EN (no matching Chinese example): List all available date/time formats:

`pueue enqueue --help`
