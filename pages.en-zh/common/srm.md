# srm

## English introduction

> Securely remove files or directories.
> Overwrites the existing data one or multiple times. Drop in replacement for rm.
> More information: <https://srm.sourceforge.net/srm.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Remove a file after a single-pass overwriting with random data:

`srm -s {{path/to/file}}`

- EN (no matching Chinese example): Remove a file after seven passes of overwriting with random data:

`srm -m {{path/to/file}}`

- EN (no matching Chinese example): Recursively remove a directory and its contents overwriting each file with a single-pass of random data:

`srm -r -s {{path/to/directory}}`

- EN (no matching Chinese example): Prompt before every removal:

`srm -i {{\*}}`
