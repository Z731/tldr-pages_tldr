# go install

## English introduction

> Compile and install packages named by the import paths.
> More information: <https://pkg.go.dev/cmd/go#hdr-Compile_and_install_packages_and_dependencies>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile and install the current package:

`go install`

- EN (no matching Chinese example): Compile and install a specific local package:

`go install {{path/to/package}}`

- EN (no matching Chinese example): Install the latest version of a program, ignoring `go.mod` in the current directory:

`go install {{golang.org/x/tools/gopls}}@{{latest}}`

- EN (no matching Chinese example): Install a program at the version selected by `go.mod` in the current directory:

`go install {{golang.org/x/tools/gopls}}`
