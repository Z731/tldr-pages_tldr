# rdfind

## English introduction

> Find files with duplicate content and get rid of them.
> More information: <https://rdfind.pauldreik.se>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Identify all duplicates in a given directory and output a summary:

`rdfind -dryrun true {{path/to/directory}}`

- EN (no matching Chinese example): Replace all duplicates with hardlinks:

`rdfind -makehardlinks true {{path/to/directory}}`

- EN (no matching Chinese example): Replace all duplicates with symlinks/soft links:

`rdfind -makesymlinks true {{path/to/directory}}`

- EN (no matching Chinese example): Delete all duplicates and do not ignore empty files:

`rdfind -deleteduplicates true -ignoreempty false {{path/to/directory}}`
