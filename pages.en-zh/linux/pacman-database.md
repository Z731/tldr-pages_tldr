# pacman --database

## English introduction

> Operate on the Arch Linux package database.
> Modify certain attributes of the installed packages.
> More information: <https://man.archlinux.org/man/pacman.8>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Mark a package as implicitly installed:

`sudo pacman --database --asdeps {{package_name}}`

- EN (no matching Chinese example): Mark a package as explicitly installed:

`sudo pacman --database --asexplicit {{package_name}}`

- EN (no matching Chinese example): Check that all the package dependencies are installed:

`pacman --database --check`

- EN (no matching Chinese example): Check the repositories to ensure all specified dependencies are available:

`pacman --database --check --check`

- EN (no matching Chinese example): Display only error messages:

`pacman --database --check --quiet`

- EN (no matching Chinese example): Display help:

`pacman --database --help`
