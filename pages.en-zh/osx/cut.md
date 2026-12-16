# cut

## English introduction

> Cut out fields from `stdin` or files.
> More information: <https://manned.org/man/freebsd-13.0/cut.1>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print a specific character/field range of each line:

`{{command}} | cut -{{c|f}} {{1|1,10|1-10|1-|-10}}`

- EN (no matching Chinese example): Print a range of each line with a specific delimiter:

`{{command}} | cut -d "{{,}}" -{{c}} {{1}}`

- EN (no matching Chinese example): Print a range of each line of a specific file:

`cut -{{c}} {{1}} {{path/to/file}}`
