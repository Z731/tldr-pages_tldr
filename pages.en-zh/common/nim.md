# nim

## English introduction

> The Nim compiler.
> Processes, compiles and links Nim language source files.
> More information: <https://nim-lang.org/docs/nimc.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile a source file:

`nim compile {{path/to/file.nim}}`

- EN (no matching Chinese example): Compile and run a source file:

`nim compile -r {{path/to/file.nim}}`

- EN (no matching Chinese example): Compile a source file with release optimizations enabled:

`nim compile -d:release {{path/to/file.nim}}`

- EN (no matching Chinese example): Build a release binary optimized for low file size:

`nim compile -d:release --opt:size {{path/to/file.nim}}`

- EN (no matching Chinese example): Generate HTML documentation for a module (output will be placed in the current directory):

`nim doc {{path/to/file.nim}}`

- EN (no matching Chinese example): Check a file for syntax and semantics:

`nim check {{path/to/file.nim}}`
