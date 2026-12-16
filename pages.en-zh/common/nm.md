# nm

## English introduction

> List symbol names in object files.
> More information: <https://manned.org/nm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List global (extern) functions in a file (prefixed with T):

`nm -g {{path/to/file.o}}`

- EN (no matching Chinese example): List only undefined symbols in a file:

`nm -u {{path/to/file.o}}`

- EN (no matching Chinese example): List all symbols, even debugging symbols:

`nm -a {{path/to/file.o}}`

- EN (no matching Chinese example): Demangle C++ symbols (make them readable):

`nm --demangle {{path/to/file.o}}`
