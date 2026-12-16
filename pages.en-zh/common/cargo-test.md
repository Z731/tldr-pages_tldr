# cargo test

## English introduction

> Execute the unit and integration tests of a Rust package.
> More information: <https://doc.rust-lang.org/cargo/commands/cargo-test.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Only run tests containing a specific string in their names:

`cargo test {{testname}}`

- EN (no matching Chinese example): Set the number of simultaneous running test cases:

`cargo test -- --test-threads={{count}}`

- EN (no matching Chinese example): Require that `Cargo.lock` is up to date:

`cargo test --locked`

- EN (no matching Chinese example): Test artifacts in release mode, with optimizations:

`cargo test --release`

- EN (no matching Chinese example): Test all packages in the workspace:

`cargo test --workspace`

- EN (no matching Chinese example): Run tests for a package:

`cargo test --package {{package}}`

- EN (no matching Chinese example): Run tests without hiding output from test executions:

`cargo test -- --nocapture`
