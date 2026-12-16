# x_x

## English introduction

> View Excel and CSV files from the command-line.
> More information: <https://github.com/kristianperkins/x_x>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): View an XLSX or CSV file:

`x_x {{file.xlsx|file.csv}}`

- EN (no matching Chinese example): View an XLSX or CSV file, using the first row as table headers:

`x_x -h {{0}} {{file.xlsx|file.csv}}`

- EN (no matching Chinese example): View a CSV file with unconventional delimiters:

`x_x --delimiter={{';'}} --quotechar={{'|'}} {{file.csv}}`
