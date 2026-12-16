# gox

## English introduction

> A tool for cross-compiling Go programs.
> More information: <https://github.com/mitchellh/gox>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile Go program in the current directory for all operating systems and architecture combinations:

`gox`

- EN (no matching Chinese example): Download and compile a Go program from a remote URL:

`gox {{url_1}} {{url_2}}`

- EN (no matching Chinese example): Compile current directory for a particular operating system:

`gox -os="{{os}}"`

- EN (no matching Chinese example): Compile current directory for a single operating system and architecture combination:

`gox -osarch="{{os}}/{{arch}}"`
