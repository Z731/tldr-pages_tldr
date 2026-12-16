# llvm-dis

## English introduction

> Converts LLVM bitcode files into human-readable LLVM Intermediate Representation (IR).
> More information: <https://www.llvm.org/docs/CommandGuide/llvm-dis.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Convert a bitcode file as LLVM IR and write the result to `stdout`:

`llvm-dis {{path/to/input.bc}} -o -`

- EN (no matching Chinese example): Convert a bitcode file to an LLVM IR file with the same filename:

`llvm-dis {{path/to/file.bc}}`

- EN (no matching Chinese example): Convert a bitcode file to LLVM IR, writing the result to the specified file:

`llvm-dis {{path/to/input.bc}} -o {{path/to/output.ll}}`
