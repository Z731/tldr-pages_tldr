# rustup

## English introduction

> Rust toolchain installer.
> Install, manage, and update Rust toolchains.
> More information: <https://github.com/rust-lang/rustup.rs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install the nightly toolchain for your system:

`rustup install nightly`

- EN (no matching Chinese example): Switch the default toolchain to nightly so that the `cargo` and `rustc` commands will use it:

`rustup default nightly`

- EN (no matching Chinese example): Use the nightly toolchain when inside the current project, but leave global settings unchanged:

`rustup override set nightly`

- EN (no matching Chinese example): Update all toolchains:

`rustup update`

- EN (no matching Chinese example): List installed toolchains:

`rustup show`

- EN (no matching Chinese example): Run cargo build with a certain toolchain:

`rustup run {{toolchain_name}} cargo build`

- EN (no matching Chinese example): Open the local rust documentation in the default web browser:

`rustup doc`
