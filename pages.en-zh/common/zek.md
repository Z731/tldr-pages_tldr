# zek

## English introduction

> Generate a Go struct from XML.
> More information: <https://github.com/miku/zek>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a Go struct from a given XML from `stdin` and display output on `stdout`:

`cat {{path/to/input.xml}} | zek`

- EN (no matching Chinese example): Generate a Go struct from a given XML from `stdin` and send output to a file:

`curl -s {{https://url/to/xml}} | zek -o {{path/to/output.go}}`

- EN (no matching Chinese example): Generate an example Go program from a given XML from `stdin` and send output to a file:

`cat {{path/to/input.xml}} | zek -p -o {{path/to/output.go}}`
