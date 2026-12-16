# ocamlfind

## English introduction

> The findlib package manager for OCaml.
> Simplifies linking executables with external libraries.
> More information: <https://projects.camlcity.org/projects/findlib.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile a source file to a native binary and link with packages:

`ocamlfind ocamlopt -package {{package1}},{{package2}} -linkpkg -o {{executable}} {{source_file.ml}}`

- EN (no matching Chinese example): Compile a source file to a bytecode binary and link with packages:

`ocamlfind ocamlc -package {{package1}},{{package2}} -linkpkg -o {{executable}} {{source_file.ml}}`

- EN (no matching Chinese example): Cross-compile for a different platform:

`ocamlfind -toolchain {{cross-toolchain}} ocamlopt -o {{executable}} {{source_file.ml}}`
