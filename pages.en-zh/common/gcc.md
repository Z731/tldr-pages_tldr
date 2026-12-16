# gcc

## English introduction

> Preprocess and compile C and C++ source files, then assemble and link them together.
> More information: <https://gcc.gnu.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile multiple source files into executable:

`gcc {{path/to/source1.c path/to/source2.c ...}} -o {{path/to/output_executable}}`

- EN (no matching Chinese example): Show common warnings, debug symbols in output, and optimize without affecting debugging:

`gcc {{path/to/source.c}} -Wall -g -Og -o {{path/to/output_executable}}`

- EN (no matching Chinese example): Include libraries from a different path:

`gcc {{path/to/source.c}} -o {{path/to/output_executable}} -I{{path/to/header}} -L{{path/to/library}} -l{{library_name}}`

- EN (no matching Chinese example): Compile source code into Assembler instructions:

`gcc -S {{path/to/source.c}}`

- EN (no matching Chinese example): Compile source code into an object file without linking:

`gcc -c {{path/to/source.c}}`
