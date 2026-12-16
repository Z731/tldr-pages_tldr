# readpe

## English introduction

> Displays information about PE files.
> More information: <https://manned.org/readpe>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display all information about a PE file:

`readpe {{path/to/executable}}`

- EN (no matching Chinese example): Display all the headers present in a PE file:

`readpe --all-headers {{path/to/executable}}`

- EN (no matching Chinese example): Display all the sections present in a PE file:

`readpe --all-sections {{path/to/executable}}`

- EN (no matching Chinese example): Display a specific header from a PE file:

`readpe --header {{dos|coff|optional}} {{path/to/executable}}`

- EN (no matching Chinese example): List all imported functions:

`readpe --imports {{path/to/executable}}`

- EN (no matching Chinese example): List all exported functions:

`readpe --exports {{path/to/executable}}`
