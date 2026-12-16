# gdu

## English introduction

> Disk usage analyzer with console interface.
> More information: <https://github.com/dundee/gdu>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Interactively show the disk usage of the current directory:

`gdu`

- EN (no matching Chinese example): Interactively show the disk usage of a given directory:

`gdu {{path/to/directory}}`

- EN (no matching Chinese example): Interactively show the disk usage of all mounted disks:

`gdu --show-disks`

- EN (no matching Chinese example): Interactively show the disk usage of the current directory but ignore some sub-directories:

`gdu --ignore-dirs {{path/to/directory1,path/to/directory2,...}}`

- EN (no matching Chinese example): Ignore paths by regular expression:

`gdu --ignore-dirs-pattern '{{.*[abc]+}}'`

- EN (no matching Chinese example): Ignore hidden directories:

`gdu --no-hidden`

- EN (no matching Chinese example): Only print the result, do not enter interactive mode:

`gdu --non-interactive {{path/to/directory}}`

- EN (no matching Chinese example): Do not show the progress in non-interactive mode (useful in scripts):

`gdu --no-progress {{path/to/directory}}`
