# nl

## English introduction

> A utility for numbering lines, either from a file, or from standard input.
> More information: <https://www.gnu.org/software/coreutils/nl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Number non-blank lines in a file:

`nl {{path/to/file}}`

- EN (no matching Chinese example): Read from standard output:

`cat {{path/to/file}} | nl {{options}} -`

- EN (no matching Chinese example): Number only the lines with printable text:

`nl -t {{path/to/file}}`

- EN (no matching Chinese example): Number all lines including blank lines:

`nl -b a {{path/to/file}}`

- EN (no matching Chinese example): Number only the body lines that match a basic regular expression (BRE) pattern:

`nl -b p'FooBar[0-9]' {{path/to/file}}`
