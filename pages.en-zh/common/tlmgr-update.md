# tlmgr update

## English introduction

> Update TeX Live packages.
> More information: <https://www.tug.org/texlive/tlmgr.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Update all TeX Live packages:

`sudo tlmgr update --all`

- EN (no matching Chinese example): Update tlmgr itself:

`sudo tlmgr update --self`

- EN (no matching Chinese example): Update a specific package:

`sudo tlmgr update {{package}}`

- EN (no matching Chinese example): Update all except a specific package:

`sudo tlmgr update --all --exclude {{package}}`

- EN (no matching Chinese example): Update all packages, making a backup of the current packages:

`sudo tlmgr update --all --backup`

- EN (no matching Chinese example): Update a specific package without updating its dependencies:

`sudo tlmgr update --no-depends {{package}}`

- EN (no matching Chinese example): Simulate updating all packages without making any changes:

`sudo tlmgr update --all --dry-run`
