# cargo add

## English introduction

> Add dependencies to a Rust project's `Cargo.toml` file.
> More information: <https://doc.rust-lang.org/cargo/commands/cargo-add.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Add the latest version of a dependency to the current project:

`cargo add {{dependency}}`

- EN (no matching Chinese example): Add a specific version of a dependency:

`cargo add {{dependency}}@{{version}}`

- EN (no matching Chinese example): Add a dependency and enable one or more specific features:

`cargo add {{dependency}} --features {{feature_1}},{{feature_2}}`

- EN (no matching Chinese example): Add an optional dependency, which then gets exposed as a feature of the crate:

`cargo add {{dependency}} --optional`

- EN (no matching Chinese example): Add a local crate as a dependency:

`cargo add --path {{path/to/crate}}`

- EN (no matching Chinese example): Add a development or build dependency:

`cargo add {{dependency}} --{{dev|build}}`

- EN (no matching Chinese example): Add a dependency with all default features disabled:

`cargo add {{dependency}} --no-default-features`
