# goreload

## English introduction

> Live reload utility for Go programs.
> More information: <https://github.com/acoshift/goreload>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Set the name of the binary file to watch (defaults to `.goreload`):

`goreload -b {{path/to/binary}} {{path/to/file}}.go`

- EN (no matching Chinese example): Set a custom log prefix (defaults to `goreload`):

`goreload --logPrefix {{prefix}} {{path/to/file}}.go`

- EN (no matching Chinese example): Reload whenever any file changes:

`goreload --all`
