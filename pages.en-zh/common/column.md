# column

## English introduction

> Format standard input or a file into multiple columns.
> Columns are filled before rows; the default separator is a whitespace.
> More information: <https://manned.org/column>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Format the output of a command for a 30 characters wide display:

`printf "header1 header2\nbar foo\n" | column --output-width {{30}}`

- EN (no matching Chinese example): Split columns automatically and auto-align them in a tabular format:

`printf "header1 header2\nbar foo\n" | column --table`

- EN (no matching Chinese example): Specify the column delimiter character for the `--table` option (e.g. "," for CSV) (defaults to whitespace):

`printf "header1,header2\nbar,foo\n" | column --table --separator {{,}}`

- EN (no matching Chinese example): Fill rows before filling columns:

`printf "header1\nbar\nfoobar\n" | column --output-width {{30}} --fillrows`
