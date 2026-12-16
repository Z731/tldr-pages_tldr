# cargo

## English introduction

> Manage Rust projects and their module dependencies (crates).
> Some subcommands such as `cargo build` have their own usage documentation.
> More information: <https://crates.io>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Search for crates:

`cargo search {{search_string}}`

- EN (no matching Chinese example): Install a crate:

`cargo install {{crate_name}}`

- EN (no matching Chinese example): List installed crates:

`cargo install --list`

- EN (no matching Chinese example): Create a new binary or library Rust project in the current directory:

`cargo init --{{bin|lib}}`

- EN (no matching Chinese example): Create a new binary or library Rust project in the specified directory:

`cargo new {{path/to/directory}} --{{bin|lib}}`

- EN (no matching Chinese example): Build the Rust project in the current directory:

`cargo build`

- EN (no matching Chinese example): Build the rust project in the current directory using the nightly compiler:

`cargo +nightly build`

- EN (no matching Chinese example): Build using a specific number of threads (default is the number of CPU cores):

`cargo build --jobs {{number_of_threads}}`
