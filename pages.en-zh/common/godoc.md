# godoc

## English introduction

> Show documentation for go packages.
> More information: <https://godoc.org/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display help for package "fmt":

`godoc {{fmt}}`

- EN (no matching Chinese example): Display help for the function "Printf" of "fmt" package:

`godoc {{fmt}} {{Printf}}`

- EN (no matching Chinese example): Serve documentation as a web server on port 6060:

`godoc -http=:{{6060}}`

- EN (no matching Chinese example): Create an index file:

`godoc -write_index -index_files={{path/to/file}}`

- EN (no matching Chinese example): Use the given index file to search the docs:

`godoc -http=:{{6060}} -index -index_files={{path/to/file}}`
