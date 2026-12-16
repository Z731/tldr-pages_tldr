# cut

## English introduction

> Cut out fields from `stdin` or files.
> More information: <https://www.gnu.org/software/coreutils/cut>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print a specific character/field range of each line:

`{{command}} | cut --{{characters|fields}}={{1|1,10|1-10|1-|-10}}`

- EN (no matching Chinese example): Print a range of each line with a specific delimiter:

`{{command}} | cut --delimiter="{{,}}" --{{fields}}={{1}}`

- EN (no matching Chinese example): Print a range of each line of the specific file:

`cut --{{characters}}={{1}} {{path/to/file}}`
