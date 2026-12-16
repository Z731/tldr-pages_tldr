# in2csv

## English introduction

> Converts various tabular data formats into CSV.
> Included in csvkit.
> More information: <https://csvkit.readthedocs.io/en/latest/scripts/in2csv.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert an XLS file to CSV:

`in2csv {{data.xls}}`

- EN (no matching Chinese example): Convert a DBF file to a CSV file:

`in2csv {{data.dbf}} > {{data.csv}}`

- EN (no matching Chinese example): Convert a specific sheet from an XLSX file to CSV:

`in2csv --sheet={{sheet_name}} {{data.xlsx}}`

- EN (no matching Chinese example): Pipe a JSON file to in2csv:

`cat {{data.json}} | in2csv -f json > {{data.csv}}`
