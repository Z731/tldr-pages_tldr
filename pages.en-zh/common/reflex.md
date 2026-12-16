# reflex

## English introduction

> Tool to watch a directory and rerun a command when certain files change.
> More information: <https://github.com/cespare/reflex>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Rebuild with `make` if any file changes:

`reflex make`

- EN (no matching Chinese example): Compile and run Go application if any `.go` file changes:

`reflex --regex='{{\.go$}}' {{go run .}}`

- EN (no matching Chinese example): Ignore a directory when watching for changes:

`reflex --inverse-regex='{{^dir/}}' {{command}}`

- EN (no matching Chinese example): Run command when reflex starts and restarts on file changes:

`reflex --start-service=true {{command}}`

- EN (no matching Chinese example): Substitute the filename that changed in:

`reflex -- echo {}`
