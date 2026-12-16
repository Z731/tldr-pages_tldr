# iverilog

## English introduction

> Preprocesses and compiles Verilog HDL (IEEE-1364) code into executable programs for simulation.
> More information: <https://github.com/steveicarus/iverilog>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile a source file into an executable:

`iverilog {{path/to/source.v}} -o {{path/to/executable}}`

- EN (no matching Chinese example): Compile a source file into an executable while displaying all warnings:

`iverilog {{path/to/source.v}} -Wall -o {{path/to/executable}}`

- EN (no matching Chinese example): Compile and run explicitly using the VVP runtime:

`iverilog -o {{path/to/executable}} -tvvp {{path/to/source.v}}`

- EN (no matching Chinese example): Compile using Verilog library files from a different path:

`iverilog {{path/to/source.v}} -o {{path/to/executable}} -I{{path/to/library_directory}}`

- EN (no matching Chinese example): Preprocess Verilog code without compiling:

`iverilog -E {{path/to/source.v}}`
