# strings

## English introduction

> Find printable strings in an object file or binary.
> More information: <https://manned.org/strings>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print all strings in a binary:

`strings {{path/to/file}}`

- EN (no matching Chinese example): Limit results to strings at least *length* characters long:

`strings -n {{length}} {{path/to/file}}`

- EN (no matching Chinese example): Prefix each result with its offset within the file:

`strings -t d {{path/to/file}}`

- EN (no matching Chinese example): Prefix each result with its offset within the file in hexadecimal:

`strings -t x {{path/to/file}}`
