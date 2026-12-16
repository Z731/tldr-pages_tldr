# rustc

## English introduction

> The Rust compiler.
> Processes, compiles and links Rust language source files.
> More information: <https://doc.rust-lang.org/rustc>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Compile a single file:

`rustc {{path/to/file.rs}}`

- EN (no matching Chinese example): Compile with high optimization:

`rustc -O {{path/to/file.rs}}`

- EN (no matching Chinese example): Compile with debugging information:

`rustc -g {{path/to/file.rs}}`

- EN (no matching Chinese example): Compile with architecture-specific optimizations for the current CPU:

`rustc -C target-cpu=native {{path/to/file.rs}}`

- EN (no matching Chinese example): Display architecture-specific optimizations for the current CPU:

`rustc -C target-cpu=native --print cfg`

- EN (no matching Chinese example): Display target list:

`rustc --print target-list`

- EN (no matching Chinese example): Compile for a specific target:

`rustc --target {{target_triple}} {{path/to/file.rs}}`
