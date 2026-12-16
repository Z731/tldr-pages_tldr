# chattr

## English introduction

> Change attributes of files or directories.
> More information: <https://manned.org/chattr>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Make a file or directory immutable to changes and deletion, even by superuser:

`chattr +i {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Make a file or directory mutable:

`chattr -i {{path/to/file_or_directory}}`

- EN (no matching Chinese example): Recursively make an entire directory and contents immutable:

`chattr -R +i {{path/to/directory}}`
