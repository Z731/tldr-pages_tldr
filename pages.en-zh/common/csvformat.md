# csvformat

## English introduction

> Convert a CSV file to a custom output format.
> Included in csvkit.
> More information: <https://csvkit.readthedocs.io/en/latest/scripts/csvformat.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert to a tab-delimited file (TSV):

`csvformat -T {{data.csv}}`

- EN (no matching Chinese example): Convert delimiters to a custom character:

`csvformat -D "{{custom_character}}" {{data.csv}}`

- EN (no matching Chinese example): Convert line endings to carriage return (^M) + line feed:

`csvformat -M "{{\r\n}}" {{data.csv}}`

- EN (no matching Chinese example): Minimize use of quote characters:

`csvformat -U 0 {{data.csv}}`

- EN (no matching Chinese example): Maximize use of quote characters:

`csvformat -U 1 {{data.csv}}`
