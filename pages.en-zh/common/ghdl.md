# ghdl

## English introduction

> Open-source simulator for the VHDL language.
> More information: <https://ghdl.free.fr>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Analyze a VHDL source file and produce an object file:

`ghdl -a {{filename.vhdl}}`

- EN (no matching Chinese example): Elaborate a design (where `{{design}}` is the name of a configuration unit, entity unit or architecture unit):

`ghdl -e {{design}}`

- EN (no matching Chinese example): Run an elaborated design:

`ghdl -r {{design}}`

- EN (no matching Chinese example): Run an elaborated design and dump output to a waveform file:

`ghdl -r {{design}} --wave={{output.ghw}}`

- EN (no matching Chinese example): Check the syntax of a VHDL source file:

`ghdl -s {{filename.vhdl}}`

- EN (no matching Chinese example): Display the help page:

`ghdl --help`
