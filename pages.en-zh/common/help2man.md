# help2man

## English introduction

> Produce simple man pages from an executable's `--help` and `--version` output.
> More information: <https://www.gnu.org/software/help2man>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Generate a man page for an executable:

`help2man {{executable}}`

- EN (no matching Chinese example): Specify the "name" paragraph in the man page:

`help2man {{executable}} --name {{name}}`

- EN (no matching Chinese example): Specify the section for the man page (defaults to 1):

`help2man {{executable}} --section {{section}}`

- EN (no matching Chinese example): Output to a file instead of `stdout`:

`help2man {{executable}} --output {{path/to/file}}`

- EN (no matching Chinese example): Display detailed help:

`help2man --help`
