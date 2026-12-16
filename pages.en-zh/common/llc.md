# llc

## English introduction

> Compiles LLVM Intermediate Representation or bitcode to target-specific assembly language.
> More information: <https://www.llvm.org/docs/CommandGuide/llc.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile a bitcode or IR file to an assembly file with the same base name:

`llc {{path/to/file.ll}}`

- EN (no matching Chinese example): Enable all optimizations:

`llc -O3 {{path/to/input.ll}}`

- EN (no matching Chinese example): Output assembly to a specific file:

`llc --output {{path/to/output.s}}`

- EN (no matching Chinese example): Emit fully relocatable, position independent code:

`llc -relocation-model=pic {{path/to/input.ll}}`
