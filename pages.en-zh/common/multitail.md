# multitail

## English introduction

> Extension of tail.
> More information: <https://manned.org/multitail>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Tail all files matching a pattern in a single stream:

`multitail -Q 1 '{{pattern}}'`

- EN (no matching Chinese example): Tail all files in a directory in a single stream:

`multitail -Q 1 '{{path/to/directory}}/*'`

- EN (no matching Chinese example): Automatically add new files to a window:

`multitail -Q {{pattern}}`

- EN (no matching Chinese example): Show 5 logfiles while merging 2 and put them in 2 columns with only one in the left column:

`multitail -s 2 -sn 1,3 {{mergefile}} -I {{file1}} {{file2}} {{file3}} {{file4}}`
