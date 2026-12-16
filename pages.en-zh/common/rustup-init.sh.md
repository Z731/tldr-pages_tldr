# rustup-init.sh

## English introduction

> Script to install `rustup` and the Rust toolchain.
> More information: <https://forge.rust-lang.org/infra/other-installation-methods.html#rustup>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Download and run `rustup-init` to install `rustup` and the default Rust toolchain:

`curl https://sh.rustup.rs -sSf | sh -s`

- EN (no matching Chinese example): Download and run `rustup-init` and pass arguments to it:

`curl https://sh.rustup.rs -sSf | sh -s -- {{arguments}}`

- EN (no matching Chinese example): Run `rustup-init` and specify additional components or targets to install:

`rustup-init.sh --target {{target}} --component {{component}}`

- EN (no matching Chinese example): Run `rustup-init` and specify the default toolchain to install:

`rustup-init.sh --default-toolchain {{toolchain}}`

- EN (no matching Chinese example): Run `rustup-init` and do not install any toolchain:

`rustup-init.sh --default-toolchain {{none}}`

- EN (no matching Chinese example): Run `rustup-init` and specify an installation profile:

`rustup-init.sh --profile {{minimal|default|complete}}`

- EN (no matching Chinese example): Run `rustup-init` without asking for confirmation:

`rustup-init.sh -y`
