# dvc add

## English introduction

> Add changed files to the index.
> More information: <https://dvc.org/doc/command-reference/add>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add a single target file to the index:

`dvc add {{path/to/file}}`

- EN (no matching Chinese example): Add a target directory to the index:

`dvc add {{path/to/directory}}`

- EN (no matching Chinese example): Recursively add all the files in a given target directory:

`dvc add --recursive {{path/to/directory}}`

- EN (no matching Chinese example): Add a target file with a custom `.dvc` filename:

`dvc add --file {{custom_name.dvc}} {{path/to/file}}`
