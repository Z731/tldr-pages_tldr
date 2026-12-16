# expand

## English introduction

> Convert tabs to spaces.
> More information: <https://www.gnu.org/software/coreutils/expand>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert tabs in each file to spaces, writing to standard output:

`expand {{path/to/file}}`

- EN (no matching Chinese example): Convert tabs to spaces, reading from standard input:

`expand`

- EN (no matching Chinese example): Do not convert tabs after non blanks:

`expand -i {{path/to/file}}`

- EN (no matching Chinese example): Have tabs a certain number of characters apart, not 8:

`expand -t={{number}} {{path/to/file}}`

- EN (no matching Chinese example): Use a comma separated list of explicit tab positions:

`expand -t={{1,4,6}}`
