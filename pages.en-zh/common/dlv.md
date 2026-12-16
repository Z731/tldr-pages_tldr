# dlv

## English introduction

> Debugger for the Go programming language.
> More information: <https://github.com/go-delve/delve/blob/master/Documentation/usage/dlv.md>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile and begin debugging the main package in the current directory (by default, with no arguments):

`dlv debug`

- EN (no matching Chinese example): Compile and begin debugging a specific package:

`dlv debug {{package}} {{arguments}}`

- EN (no matching Chinese example): Compile a test binary and begin debugging the compiled program:

`dlv test`

- EN (no matching Chinese example): Connect to a headless debug server:

`dlv connect {{ip_address}}`

- EN (no matching Chinese example): Attach to a running process and begin debugging:

`div attach {{pid}}`

- EN (no matching Chinese example): Compile and begin tracing a program:

`dlv trace {{package}} --regexp '{{regular_expression}}'`
