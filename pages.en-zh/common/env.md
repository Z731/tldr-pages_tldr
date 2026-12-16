# env

## English introduction

> Show the environment or run a program in a modified environment.
> More information: <https://www.gnu.org/software/coreutils/env>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show the environment:

`env`

- EN (no matching Chinese example): Run a program. Often used in scripts after the shebang (#!) for looking up the path to the program:

`env {{program}}`

- EN (no matching Chinese example): Clear the environment and run a program:

`env -i {{program}}`

- EN (no matching Chinese example): Remove variable from the environment and run a program:

`env -u {{variable}} {{program}}`

- EN (no matching Chinese example): Set a variable and run a program:

`env {{variable}}={{value}} {{program}}`

- EN (no matching Chinese example): Set multiple variables and run a program:

`env {{variable1}}={{value}} {{variable2}}={{value}} {{variable3}}={{value}} {{program}}`
