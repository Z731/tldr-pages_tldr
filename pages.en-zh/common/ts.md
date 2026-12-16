# ts

## English introduction

> Add timestamps to every line from standard input.
> More information: <https://joeyh.name/code/moreutils/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add a timestamp to the beginning of each line:

`{{some_command}} | ts`

- EN (no matching Chinese example): Add timestamps with microsecond precision:

`{{some_command}} | ts "{{%b %d %H:%M:%.S}}"`

- EN (no matching Chinese example): Add [i]ncremental timestamps with microsecond precision, starting from zero:

`{{some_command}} | ts -i "{{%H:%M:%.S}}"`

- EN (no matching Chinese example): Convert existing timestamps in a text file (eg. a log file) into [r]elative format:

`cat {{path/to/file}} | ts -r`
