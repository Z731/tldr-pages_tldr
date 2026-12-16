# rabin2

## English introduction

> Get information about binary files (ELF, PE, Java CLASS, Mach-O) - symbols, sections, linked libraries, etc.
> Comes bundled with `radare2`.
> More information: <https://manned.org/rabin2>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display general information about a binary (architecture, type, endianness):

`rabin2 -I {{path/to/binary}}`

- EN (no matching Chinese example): Display linked libraries:

`rabin2 -l {{path/to/binary}}`

- EN (no matching Chinese example): Display symbols imported from libraries:

`rabin2 -i {{path/to/binary}}`

- EN (no matching Chinese example): Display strings contained in the binary:

`rabin2 -z {{path/to/binary}}`

- EN (no matching Chinese example): Display the output in JSON:

`rabin2 -j -I {{path/to/binary}}`
