# task

## English introduction

> Command-line to-do list manager.
> More information: <https://taskwarrior.org/docs/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add a new task which is due tomorrow:

`task add {{description}} due:{{tomorrow}}`

- EN (no matching Chinese example): Update a task's priority:

`task {{task_id}} modify priority:{{H|M|L}}`

- EN (no matching Chinese example): Complete a task:

`task {{task_id}} done`

- EN (no matching Chinese example): Delete a task:

`task {{task_id}} delete`

- EN (no matching Chinese example): List all open tasks:

`task list`

- EN (no matching Chinese example): List open tasks due before the end of the week:

`task list due.before:{{eow}}`

- EN (no matching Chinese example): Show a graphical burndown chart, by day:

`task burndown.daily`

- EN (no matching Chinese example): List all reports:

`task reports`
