# scc

## English introduction

> Tool written in Go that counts lines of code.
> More information: <https://github.com/boyter/scc>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print lines of code in the current directory:

`scc`

- EN (no matching Chinese example): Print lines of code in the target directory:

`scc {{path/to/directory}}`

- EN (no matching Chinese example): Display output for every file:

`scc --by-file`

- EN (no matching Chinese example): Display output using a specific output format (defaults to `tabular`):

`scc --format {{tabular|wide|json|csv|cloc-yaml|html|html-table}}`

- EN (no matching Chinese example): Only count files with specific file extensions:

`scc --include-ext {{go, java, js}}`

- EN (no matching Chinese example): Exclude directories from being counted:

`scc --exclude-dir {{.git,.hg}}`

- EN (no matching Chinese example): Display output and sort by column (defaults to by files):

`scc --sort {{files|name|lines|blanks|code|comments|complexity}}`

- EN (no matching Chinese example): Print help for scc:

`scc -h`
