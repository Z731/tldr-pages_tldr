# lli

## English introduction

> Directly execute programs from LLVM bitcode.
> More information: <https://www.llvm.org/docs/CommandGuide/lli.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Execute a bitcode or IR file:

`lli {{path/to/file.ll}}`

- EN (no matching Chinese example): Execute with command line arguments:

`lli {{path/to/file.ll}} {{argument1 argument2 ...}}`

- EN (no matching Chinese example): Enable all optimizations:

`lli -O3 {{path/to/file.ll}}`

- EN (no matching Chinese example): Load a dynamic library before linking:

`lli --dlopen={{path/to/library.dll}} {{path/to/file.ll}}`
