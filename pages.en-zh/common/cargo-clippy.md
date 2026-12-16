# cargo clippy

## English introduction

> A collection of lints to catch common mistakes and improve your Rust code.
> More information: <https://github.com/rust-lang/rust-clippy>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Run checks over the code in the current directory:

`cargo clippy`

- EN (no matching Chinese example): Require that `Cargo.lock` is up to date:

`cargo clippy --locked`

- EN (no matching Chinese example): Run checks on all packages in the workspace:

`cargo clippy --workspace`

- EN (no matching Chinese example): Run checks for a package:

`cargo clippy --package {{package}}`

- EN (no matching Chinese example): Treat warnings as errors:

`cargo clippy -- --deny warnings`

- EN (no matching Chinese example): Run checks and ignore warnings:

`cargo clippy -- --allow warnings`

- EN (no matching Chinese example): Apply Clippy suggestions automatically:

`cargo clippy --fix`
