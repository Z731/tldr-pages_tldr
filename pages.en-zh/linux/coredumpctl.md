# coredumpctl

## English introduction

> Retrieve and process saved core dumps and metadata.
> More information: <https://www.freedesktop.org/software/systemd/man/coredumpctl.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all captured core dumps:

`coredumpctl list`

- EN (no matching Chinese example): List captured core dumps for a program:

`coredumpctl list {{program}}`

- EN (no matching Chinese example): Show information about the core dumps matching a program with `PID`:

`coredumpctl info {{PID}}`

- EN (no matching Chinese example): Invoke debugger using the last core dump of a program:

`coredumpctl debug {{program}}`

- EN (no matching Chinese example): Extract the last core dump of a program to a file:

`coredumpctl --output={{path/to/file}} dump {{program}}`
