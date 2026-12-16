# paste

## English introduction

> Merge lines of files.
> More information: <https://www.gnu.org/software/coreutils/paste>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Join all the lines into a single line, using TAB as delimiter:

`paste -s {{path/to/file}}`

- EN (no matching Chinese example): Join all the lines into a single line, using the specified delimiter:

`paste -s -d {{delimiter}} {{path/to/file}}`

- EN (no matching Chinese example): Merge two files side by side, each in its column, using TAB as delimiter:

`paste {{file1}} {{file2}}`

- EN (no matching Chinese example): Merge two files side by side, each in its column, using the specified delimiter:

`paste -d {{delimiter}} {{file1}} {{file2}}`

- EN (no matching Chinese example): Merge two files, with lines added alternatively:

`paste -d '\n' {{file1}} {{file2}}`
