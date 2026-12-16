# wapm

## English introduction

> The WebAssembly package manager.
> More information: <https://wapm.io/help/reference>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Interactively create a new `wapm.toml` file:

`wapm init`

- EN (no matching Chinese example): Download all the packages listed as dependencies in `wapm.toml`:

`wapm install`

- EN (no matching Chinese example): Download a specific version of a package and add it to the list of dependencies in wapm.toml:

`wapm install {{package_name}}@{{version}}`

- EN (no matching Chinese example): Download a package and install it globally:

`wapm install --global {{package_name}}`

- EN (no matching Chinese example): Uninstall a package and remove it from the list of dependencies in `wapm.toml`:

`wapm uninstall {{package_name}}`

- EN (no matching Chinese example): Print a tree of locally installed dependencies:

`wapm list`

- EN (no matching Chinese example): List top-level globally installed packages:

`wapm list --global`

- EN (no matching Chinese example): Execute a package command using the Wasmer runtime:

`wapm run {{command_name}} {{arguments}}`
