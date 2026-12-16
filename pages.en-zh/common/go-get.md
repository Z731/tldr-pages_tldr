# go get

## English introduction

> Add a dependency package, or download packages in legacy GOPATH mode.
> More information: <https://pkg.go.dev/cmd/go#hdr-Add_dependencies_to_current_module_and_install_them>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add a specified package to `go.mod` in module-mode or install the package in GOPATH-mode:

`go get {{example.com/pkg}}`

- EN (no matching Chinese example): Modify the package with a given version in module-aware mode:

`go get {{example.com/pkg}}@{{v1.2.3}}`

- EN (no matching Chinese example): Remove a specified package:

`go get {{example.com/pkg}}@{{none}}`
