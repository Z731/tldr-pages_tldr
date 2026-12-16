# keep-header

## English introduction

> Keep first line untouched by a command, passing it directly to `stdout`.
> More information: <https://github.com/eBay/tsv-utils#keep-header>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Sort a file and keep the first line at the top:

`keep-header {{path/to/file}} -- sort`

- EN (no matching Chinese example): Output first line directly to `stdout`, passing the remainder of the file through the specified command:

`keep-header {{path/to/file}} -- {{command}}`

- EN (no matching Chinese example): Read from `stdin`, sorting all except the first line:

`cat {{path/to/file}} | keep-header -- {{command}}`

- EN (no matching Chinese example): Grep a file, keeping the first line regardless of the search pattern:

`keep-header {{path/to/file}} -- grep {{pattern}}`
