# cargo build

## English introduction

> Compile a local package and all of its dependencies.
> More information: <https://doc.rust-lang.org/cargo/commands/cargo-build.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Build the package or packages defined by the `Cargo.toml` manifest file in the local path:

`cargo build`

- EN (no matching Chinese example): Build artifacts in release mode, with optimizations:

`cargo build --release`

- EN (no matching Chinese example): Require that `Cargo.lock` is up to date:

`cargo build --locked`

- EN (no matching Chinese example): Build all packages in the workspace:

`cargo build --workspace`

- EN (no matching Chinese example): Build a specific package:

`cargo build --package {{package}}`

- EN (no matching Chinese example): Build only the specified binary:

`cargo build --bin {{name}}`

- EN (no matching Chinese example): Build only the specified test target:

`cargo build --test {{testname}}`
