# emerge

## English introduction

> Gentoo Linux package manager utility.
> For equivalent commands in other package managers, see <https://wiki.archlinux.org/title/Pacman/Rosetta>.
> More information: <https://wiki.gentoo.org/wiki/Portage#emerge>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Synchronize all packages:

`emerge --sync`

- EN (no matching Chinese example): Update all packages, including dependencies:

`emerge -uDNav @world`

- EN (no matching Chinese example): Resume a failed updated, skipping the failing package:

`emerge --resume --skipfirst`

- EN (no matching Chinese example): Install a new package, with confirmation:

`emerge -av {{package_name}}`

- EN (no matching Chinese example): Remove a package, with confirmation:

`emerge -Cav {{package_name}}`

- EN (no matching Chinese example): Remove orphaned packages (that were installed only as dependencies):

`emerge -avc`

- EN (no matching Chinese example): Search the package database for a keyword:

`emerge -S {{keyword}}`
