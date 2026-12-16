# clang

## English introduction

> Compiler for C, C++, and Objective-C source files. Can be used as a drop-in replacement for GCC.
> More information: <https://clang.llvm.org/docs/ClangCommandLineReference.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile a source code file into an executable binary:

`clang {{input_source.c}} -o {{output_executable}}`

- EN (no matching Chinese example): Activate output of all errors and warnings:

`clang {{input_source.c}} -Wall -o {{output_executable}}`

- EN (no matching Chinese example): Include libraries located at a different path than the source file:

`clang {{input_source.c}} -o {{output_executable}} -I{{header_path}} -L{{library_path}} -l{{library_name}}`

- EN (no matching Chinese example): Compile source code into LLVM Intermediate Representation (IR):

`clang -S -emit-llvm {{file.c}} -o {{file.ll}}`

- EN (no matching Chinese example): Compile source code without linking:

`clang -c {{input_source.c}}`
