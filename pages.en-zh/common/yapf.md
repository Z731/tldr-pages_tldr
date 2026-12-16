# yapf

## English introduction

> Python style guide checker.
> More information: <https://github.com/google/yapf>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a diff of the changes that would be made, without making them (dry-run):

`yapf --diff {{path/to/file}}`

- EN (no matching Chinese example): Format the file in-place and display a diff of the changes:

`yapf --diff --in-place {{path/to/file}}`

- EN (no matching Chinese example): Recursively format all Python files in a directory, concurrently:

`yapf --recursive --in-place --style {{pep8}} --parallel {{path/to/directory}}`
