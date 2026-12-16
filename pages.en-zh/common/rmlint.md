# rmlint

## English introduction

> Identify duplicate files or directories, and other filesystem issues.
> More information: <https://rmlint.readthedocs.io/en/latest/rmlint.1.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check a directory for duplicates, empty files, and other issues:

`rmlint {{path/to/directory}}`

- EN (no matching Chinese example): Delete duplicate files found by an execution of `rmlint`:

`./rmlint.sh`

- EN (no matching Chinese example): Find duplicate directory trees:

`rmlint --merge-directories {{path/to/directory}}`

- EN (no matching Chinese example): Mark files at lower path [d]epth as originals:

`rmlint --rank-by={{d}} {{path/to/directory}}`

- EN (no matching Chinese example): Mark files with shortest name [l]ength as originals:

`rmlint --rank-by={{l}} {{path/to/directory}}`

- EN (no matching Chinese example): Find only duplicates that have the same filename in addition to the same contents:

`rmlint --match-basename {{path/to/directory}}`

- EN (no matching Chinese example): Find all duplicates with the same extension:

`rmlint --match-extension {{path/to/directory}}`
