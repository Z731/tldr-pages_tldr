# textql

## English introduction

> Execute SQL against structured text like csv or tsv files.
> More information: <https://github.com/dinedal/textql>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print the lines in the specified `.csv` file that match a SQL query to `stdout`:

`textql -sql "{{SELECT * FROM filename}}" {{path/to/filename.csv}}`

- EN (no matching Chinese example): Query `.tsv` file:

`textql -dlm=tab -sql "{{SELECT * FROM filename}}" {{path/to/filename.tsv}}`

- EN (no matching Chinese example): Query file with header row:

`textql -dlm={{delimiter}} -header -sql "{{SELECT * FROM filename}}" {{path/to/filename.csv}}`

- EN (no matching Chinese example): Read data from `stdin`:

`cat {{path/to/file}} | textql -sql "{{SELECT * FROM stdin}}"`

- EN (no matching Chinese example): Join two files on a specified common column:

`textql -header -sql "SELECT * FROM {{file1}} JOIN {{file2}} ON {{file1}}.{{c1}} = {{file2}}.{{c1}} LIMIT {{10}}" -output-header {{path/to/file1.csv}} {{path/to/file2.csv}}`

- EN (no matching Chinese example): Format output using an output delimiter with an output header line:

`textql -output-dlm={{delimiter}} -output-header -sql "SELECT {{column}} AS {{alias}} FROM {{filename}}" {{path/to/filename.csv}}`
