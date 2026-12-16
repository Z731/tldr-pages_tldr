# go tool

## English introduction

> Run a specific Go tool or command.
> Execute a Go command as a stand-alone binary, typically for debugging.
> More information: <https://pkg.go.dev/cmd/go#hdr-Run_specified_go_tool>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List available tools:

`go tool`

- EN (no matching Chinese example): Run the go link tool:

`go tool link {{path/to/main.o}}`

- EN (no matching Chinese example): Print the command that would be executed, but do not execute it (similar to `whereis`):

`go tool -n {{command}} {{arguments}}`

- EN (no matching Chinese example): Display documentation for a specified tool:

`go tool {{command}} --help`
