# ldd

## English introduction

> Display shared library dependencies of a binary.
> Do not use on an untrusted binary, use objdump for that instead.
> More information: <https://manned.org/ldd>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display shared library dependencies of a binary:

`ldd {{path/to/binary}}`

- EN (no matching Chinese example): Display all information about dependencies:

`ldd --verbose {{path/to/binary}}`

- EN (no matching Chinese example): Display unused direct dependencies:

`ldd --unused {{path/to/binary}}`

- EN (no matching Chinese example): Report missing data objects and perform data relocations:

`ldd --data-relocs {{path/to/binary}}`

- EN (no matching Chinese example): Report missing data objects and functions, and perform relocations for both:

`ldd --function-relocs {{path/to/binary}}`
