# topydo

## English introduction

> A to-do list application that uses the todo.txt format.
> More information: <https://github.com/topydo/topydo>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add a to-do to a specific project with a given context:

`topydo add "{{todo_message}} +{{project_name}} @{{context_name}}"`

- EN (no matching Chinese example): Add a to-do with a due date of tomorrow with a priority of `A`:

`topydo add "(A) {{todo _message}} due:{{1d}}"`

- EN (no matching Chinese example): Add a to-do with a due date of Friday:

`topydo add "{{todo_message}} due:{{fri}}"`

- EN (no matching Chinese example): Add a non-strict repeating to-do (next due = now + rec):

`topydo add "water flowers due:{{mon}} rec:{{1w}}"`

- EN (no matching Chinese example): Add a strict repeating to-do (next due = current due + rec):

`topydo add "{{todo_message}} due:{{2020-01-01}} rec:{{+1m}}"`

- EN (no matching Chinese example): Revert the last `topydo` command executed:

`topydo revert`
