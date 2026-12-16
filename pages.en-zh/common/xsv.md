# xsv

## English introduction

> A CSV command-line toolkit written in Rust.
> More information: <https://github.com/BurntSushi/xsv>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Inspect the headers of a file:

`xsv headers {{path/to/file.csv}}`

- EN (no matching Chinese example): Count the number of entries:

`xsv count {{path/to/file.csv}}`

- EN (no matching Chinese example): Get an overview of the shape of entries:

`xsv stats {{path/to/file.csv}} | xsv table`

- EN (no matching Chinese example): Select a few columns:

`xsv select {{column_a,column_b}} {{path/to/file.csv}}`

- EN (no matching Chinese example): Show 10 random entries:

`xsv sample {{10}} {{path/to/file.csv}}`

- EN (no matching Chinese example): Join a column from one file to another:

`xsv join --no-case {{column_a}} {{path/to/file/a.csv}} {{column_b}} {{path/to/file/b.csv}} | xsv table`
