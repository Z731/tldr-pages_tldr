# go test

## English introduction

> Tests Go packages (files have to end with `_test.go`).
> More information: <https://golang.org/cmd/go/#hdr-Testing_flags>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Test the package found in the current directory:

`go test`

- EN (no matching Chinese example): [v]erbosely test the package in the current directory:

`go test -v`

- EN (no matching Chinese example): Test the packages in the current directory and all subdirectories (note the `...`):

`go test -v ./...`

- EN (no matching Chinese example): Test the package in the current directory and run all benchmarks:

`go test -v -bench .`

- EN (no matching Chinese example): Test the package in the current directory and run all benchmarks for 50 seconds:

`go test -v -bench . -benchtime {{50s}}`

- EN (no matching Chinese example): Test the package with coverage analysis:

`go test -cover`
