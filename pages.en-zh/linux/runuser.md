# runuser

## English introduction

> Run commands as a specific user and group without asking for password (needs root privileges).
> More information: <https://manned.org/runuser>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run command as a different user:

`runuser {{user}} -c '{{command}}'`

- EN (no matching Chinese example): Run command as a different user and group:

`runuser {{user}} -g {{group}} -c '{{command}}'`

- EN (no matching Chinese example): Start a login shell as a specific user:

`runuser {{user}} -l`

- EN (no matching Chinese example): Specify a shell for running instead of the default shell (also works for login):

`runuser {{user}} -s {{/bin/sh}}`

- EN (no matching Chinese example): Preserve the entire environment of root (only if `--login` is not specified):

`runuser {{user}} --preserve-environment -c '{{command}}'`
