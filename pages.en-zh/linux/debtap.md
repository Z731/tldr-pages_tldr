# debtap

## English introduction

> Convert Debian packages into Arch Linux packages.
> See also: `pacman-upgrade`.
> More information: <https://github.com/helixarch/debtap>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Update debtap database (before the first run):

`sudo debtap --update`

- EN (no matching Chinese example): Convert the specified package:

`debtap {{path/to/package.deb}}`

- EN (no matching Chinese example): Convert the specified package bypassing all questions, except for editing metadata files:

`debtap --quiet {{path/to/package.deb}}`

- EN (no matching Chinese example): Generate a PKGBUILD file:

`debtap --pkgbuild {{path/to/package.deb}}`
