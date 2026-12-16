# go vet

## English introduction

> Check Go source code and report suspicious constructs (e.g. lint your Go source files).
> Go vet returns a non-zero exit code if problems are found; returns a zero exit code if no problems are found.
> More information: <https://pkg.go.dev/cmd/vet>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check the Go package in the current directory:

`go vet`

- EN (no matching Chinese example): Check the Go package in the specified path:

`go vet {{path/to/file_or_directory}}`

- EN (no matching Chinese example): List available checks that can be run with go vet:

`go tool vet help`

- EN (no matching Chinese example): View details and flags for a particular check:

`go tool vet help {{check_name}}`

- EN (no matching Chinese example): Display offending lines plus N lines of surrounding context:

`go vet -c={{N}}`

- EN (no matching Chinese example): Output analysis and errors in JSON format:

`go vet -json`
