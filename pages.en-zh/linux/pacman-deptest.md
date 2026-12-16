# pacman --deptest

## English introduction

> Check each dependency specified and return a list of dependencies that are not currently satisfied on the system.
> More information: <https://man.archlinux.org/man/pacman.8>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Print the package names of the dependencies that aren't installed:

`pacman --deptest {{package_name1}} {{package_name2}}`

- EN (no matching Chinese example): Check if the installed package satisfies the given minimum version:

`pacman --deptest "{{bash>=5}}"`

- EN (no matching Chinese example): Check if a later version of a package is installed:

`pacman --deptest "{{bash>5}}"`

- EN (no matching Chinese example): Display help:

`pacman --deptest --help`
