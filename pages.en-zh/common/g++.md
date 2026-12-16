# g++

## English introduction

> Compiles C++ source files.
> Part of GCC (GNU Compiler Collection).
> More information: <https://gcc.gnu.org>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile a source code file into an executable binary:

`g++ {{path/to/source.cpp}} -o {{path/to/output_executable}}`

- EN (no matching Chinese example): Display common warnings:

`g++ {{path/to/source.cpp}} -Wall -o {{path/to/output_executable}}`

- EN (no matching Chinese example): Choose a language standard to compile for (C++98/C++11/C++14/C++17):

`g++ {{path/to/source.cpp}} -std={{c++98|c++11|c++14|c++17}} -o {{path/to/output_executable}}`

- EN (no matching Chinese example): Include libraries located at a different path than the source file:

`g++ {{path/to/source.cpp}} -o {{path/to/output_executable}} -I{{path/to/header}} -L{{path/to/library}} -l{{library_name}}`

- EN (no matching Chinese example): Compile and link multiple source code files into an executable binary:

`g++ -c {{path/to/source_1.cpp path/to/source_2.cpp ...}} && g++ -o {{path/to/output_executable}} {{path/to/source_1.o path/to/source_2.o ...}}`

- EN (no matching Chinese example): Display version:

`g++ --version`
