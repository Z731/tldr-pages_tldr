# pacman --query

## English introduction

> Arch Linux package manager utility.
> More information: <https://man.archlinux.org/man/pacman.8>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List installed packages and versions:

`pacman --query`

- EN (no matching Chinese example): List only packages and versions that were explicitly installed:

`pacman --query --explicit`

- EN (no matching Chinese example): Find which package owns a file:

`pacman --query --owns {{filename}}`

- EN (no matching Chinese example): Display information about an installed package:

`pacman --query --info {{package_name}}`

- EN (no matching Chinese example): List files owned by a package:

`pacman --query --list {{package_name}}`

- EN (no matching Chinese example): List orphan packages (installed as dependencies but not required by any package):

`pacman --query --unrequired --deps --quiet`

- EN (no matching Chinese example): List installed packages not found in the repositories:

`pacman --query --foreign`

- EN (no matching Chinese example): List outdated packages:

`pacman --query --upgrades`
