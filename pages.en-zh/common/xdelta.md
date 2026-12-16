# xdelta

## English introduction

> Delta encoding utility.
> Often used for applying patches to binary files.
> More information: <https://xdelta.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Apply a patch:

`xdelta -d -s {{path/to/input_file}} {{path/to/delta_file.xdelta}} {{path/to/output_file}}`

- EN (no matching Chinese example): Create a patch:

`xdelta -e -s {{path/to/old_file}} {{path/to/new_file}} {{path/to/output_file.xdelta}}`
