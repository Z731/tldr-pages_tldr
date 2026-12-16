# go fmt

## English introduction

> Format Go source files.
> Prints the filenames that are changed.
> More information: <https://pkg.go.dev/cmd/go#hdr-Gofmt__reformat__package_sources>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Format Go source files in the current directory:

`go fmt`

- EN (no matching Chinese example): Format a specific Go package in your import path (`$GOPATH/src`):

`go fmt {{path/to/package}}`

- EN (no matching Chinese example): Format the package in the current directory and all subdirectories (note the `...`):

`go fmt {{./...}}`

- EN (no matching Chinese example): Print what format commands would've been run, without modifying anything:

`go fmt -n`

- EN (no matching Chinese example): Print which format commands are run as they are run:

`go fmt -x`
