# cargo rustc

## English introduction

> Compile a Rust package, and pass extra options to the compiler.
> More information: <https://doc.rust-lang.org/cargo/commands/cargo-rustc.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Build the package or packages defined by the `Cargo.toml` manifest file in the current working directory:

`cargo rustc`

- EN (no matching Chinese example): Build artifacts in release mode, with optimizations:

`cargo rustc --release`

- EN (no matching Chinese example): Compile with architecture-specific optimizations for the current CPU:

`cargo rustc --release -- -C target-cpu=native`

- EN (no matching Chinese example): Compile with speed optimization:

`cargo rustc -- -C opt-level {{1|2|3}}`

- EN (no matching Chinese example): Compile with [s]ize optimization (`z` also turns off loop vectorization):

`cargo rustc -- -C opt-level {{s|z}}`

- EN (no matching Chinese example): Check if your package uses unsafe code:

`cargo rustc --lib -- -D unsafe-code`

- EN (no matching Chinese example): Build a specific package:

`cargo rustc --package {{package}}`

- EN (no matching Chinese example): Build only the specified binary:

`cargo --bin {{name}}`
