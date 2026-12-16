# dot_clean

## English introduction

> Merge ._* files with corresponding native files.
> More information: <https://ss64.com/osx/dot_clean.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Merge all `._*` files recursively:

`dot_clean {{path/to/directory}}`

- EN (no matching Chinese example): Don't recursively merge all `._*` in a directory (flat merge):

`dot_clean -f {{path/to/directory}}`

- EN (no matching Chinese example): Merge and delete all `._*` files:

`dot_clean -m {{path/to/directory}}`

- EN (no matching Chinese example): Only delete `._*` files if there's a matching native file:

`dot_clean -n {{path/to/directory}}`

- EN (no matching Chinese example): Follow symlinks:

`dot_clean -s {{path/to/directory}}`

- EN (no matching Chinese example): Print verbose output:

`dot_clean -v {{path/to/directory}}`
