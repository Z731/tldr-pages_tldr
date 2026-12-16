# dm-tool

## English introduction

> A tool to communicate with the display manager.
> More information: <https://manned.org/dm-tool>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show the greeter while keeping current desktop session open and waiting to be restored upon authentication by logged in user:

`dm-tool switch-to-greeter`

- EN (no matching Chinese example): Lock the current session:

`dm-tool lock`

- EN (no matching Chinese example): Switch to a specific user, showing an authentication prompt if required:

`dm-tool switch-to-user {{username}} {{session}}`

- EN (no matching Chinese example): Add a dynamic seat from within a running LightDM session:

`dm-tool add-seat {{xlocal}} {{name}}={{value}}`
