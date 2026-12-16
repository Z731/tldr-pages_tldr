# dpkg

## English introduction

> Debian package manager.
> Some subcommands such as `dpkg deb` have their own usage documentation.
> For equivalent commands in other package managers, see <https://wiki.archlinux.org/title/Pacman/Rosetta>.
> More information: <https://manpages.debian.org/latest/dpkg/dpkg.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Install a package:

`dpkg -i {{path/to/file.deb}}`

- EN (no matching Chinese example): Remove a package:

`dpkg -r {{package_name}}`

- EN (no matching Chinese example): List installed packages:

`dpkg -l {{pattern}}`

- EN (no matching Chinese example): List a package's contents:

`dpkg -L {{package_name}}`

- EN (no matching Chinese example): List contents of a local package file:

`dpkg -c {{path/to/file.deb}}`

- EN (no matching Chinese example): Find out which package owns a file:

`dpkg -S {{filename}}`
