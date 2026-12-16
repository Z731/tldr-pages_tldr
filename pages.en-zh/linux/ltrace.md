# ltrace

## English introduction

> Display dynamic library calls of a process.
> More information: <https://manned.org/ltrace>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print (trace) library calls of a program binary:

`ltrace ./{{program}}`

- EN (no matching Chinese example): Count library calls. Print a handy summary at the bottom:

`ltrace -c {{path/to/program}}`

- EN (no matching Chinese example): Trace calls to malloc and free, omit those done by libc:

`ltrace -e malloc+free-@libc.so* {{path/to/program}}`

- EN (no matching Chinese example): Write to file instead of terminal:

`ltrace -o {{file}} {{path/to/program}}`
