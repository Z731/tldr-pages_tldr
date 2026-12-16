# pacman --upgrade

## English introduction

> Arch Linux package manager utility.
> More information: <https://man.archlinux.org/man/pacman.8>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install one or more packages from files:

`sudo pacman --upgrade {{path/to/package1.pkg.tar.zst}} {{path/to/package2.pkg.tar.zst}}`

- EN (no matching Chinese example): Install a package without prompting:

`sudo pacman --upgrade --noconfirm {{path/to/package.pkg.tar.zst}}`

- EN (no matching Chinese example): Overwrite conflicting files during a package installation:

`sudo pacman --upgrade --overwrite {{path/to/file}} {{path/to/package.pkg.tar.zst}}`

- EN (no matching Chinese example): Install a package, skipping the dependency version checks:

`sudo pacman --upgrade --nodeps {{path/to/package.pkg.tar.zst}}`

- EN (no matching Chinese example): List packages that would be affected (does not install any packages):

`pacman --upgrade --print {{path/to/package.pkg.tar.zst}}`

- EN (no matching Chinese example): Display help:

`pacman --upgrade --help`
