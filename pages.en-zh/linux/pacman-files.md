# pacman --files

## English introduction

> Arch Linux package manager utility.
> See also `pkgfile`.
> More information: <https://man.archlinux.org/man/pacman.8>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Update the package database:

`sudo pacman --files --refresh`

- EN (no matching Chinese example): Find the package that owns a specific file:

`pacman --files {{filename}}`

- EN (no matching Chinese example): Find the package that owns a specific file, using a regular expression:

`pacman --files --regex '{{regular_expression}}'`

- EN (no matching Chinese example): List only the package names:

`pacman --files --quiet {{filename}}`

- EN (no matching Chinese example): List the files owned by a specific package:

`pacman --files --list {{package_name}}`

- EN (no matching Chinese example): List only the absolute path to the files:

`pacman --query --list --quiet {{package_name}}`

- EN (no matching Chinese example): Display help:

`pacman --files --help`
