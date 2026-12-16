# pdf-parser

## English introduction

> Identify fundamental elements of a PDF file without rendering it.
> More information: <https://blog.didierstevens.com/programs/pdf-tools>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display statistics for a PDF file:

`pdf-parser --stats {{path/to/file.pdf}}`

- EN (no matching Chinese example): Display objects of type `/Font` in a PDF file:

`pdf-parser --type={{/Font}} {{path/to/file.pdf}}`

- EN (no matching Chinese example): Search for strings in indirect objects:

`pdf-parser --search={{search_string}} {{path/to/file.pdf}}`
