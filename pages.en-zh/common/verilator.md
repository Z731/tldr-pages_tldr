# verilator

## English introduction

> Converts Verilog and SystemVerilog hardware description language (HDL) design into a C++ or SystemC model to be executed after compiling.
> More information: <https://veripool.org/guide/latest/>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Build a specific C project in the current directory:

`verilator --binary --build-jobs 0 -Wall {{path/to/source.v}}`

- EN (no matching Chinese example): Create a C++ executable in a specific folder:

`verilator --cc --exe --build --build-jobs 0 -Wall {{path/to/source.cpp}} {{path/to/output.v}}`

- EN (no matching Chinese example): Perform linting over a code in the current directory:

`verilator --lint-only -Wall`

- EN (no matching Chinese example): Create XML output about the design (files, modules, instance hierarchy, logic and data types) to feed into other tools:

`verilator --xml-output -Wall {{path/to/output.xml}}`
