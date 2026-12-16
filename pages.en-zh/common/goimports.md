# goimports

## English introduction

> Updates Go import lines, adding missing ones and removing unreferenced ones.
> More information: <https://godoc.org/golang.org/x/tools/cmd/goimports>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the completed import source file:

`goimports {{path/to/file}}.go`

- EN (no matching Chinese example): Write the result back to the source file instead of the standard output:

`goimports -w {{path/to/file}}.go`

- EN (no matching Chinese example): Display diffs and write the result back to the source file:

`goimports -w -d {{path/to/file}}.go`

- EN (no matching Chinese example): Set the import prefix string after 3rd-party packages (comma-separated list):

`goimports -local {{path/to/package}} {{path/to/file}}.go`
