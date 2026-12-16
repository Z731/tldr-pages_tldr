# json5

## English introduction

> A command-line tool for converting JSON5 files to JSON.
> More information: <https://json5.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert JSON5 `stdin` to JSON `stdout`:

`echo {{input}} | json5`

- EN (no matching Chinese example): Convert a JSON5 file to JSON and output to `stdout`:

`json5 {{path/to/input_file.json5}}`

- EN (no matching Chinese example): Convert a JSON5 file to the specified JSON file:

`json5 {{path/to/input_file.json5}} --out-file {{path/to/output_file.json}}`

- EN (no matching Chinese example): Validate a JSON5 file:

`json5 {{path/to/input_file.json5}} --validate`

- EN (no matching Chinese example): Specify the number of spaces to indent by (or "t" for tabs):

`json5 --space {{indent_amount}}`

- EN (no matching Chinese example): View available options:

`json5 --help`
