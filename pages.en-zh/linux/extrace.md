# extrace

## English introduction

> Trace exec() calls.
> More information: <https://github.com/chneukirchen/extrace>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Trace all program executions occurring on the system:

`sudo extrace`

- EN (no matching Chinese example): Run a command and only trace descendants of this command:

`sudo extrace {{command}}`

- EN (no matching Chinese example): Print the current working directory of each process:

`sudo extrace -d`

- EN (no matching Chinese example): Resolve the full path of each executable:

`sudo extrace -l`

- EN (no matching Chinese example): Display the user running each process:

`sudo extrace -u`
