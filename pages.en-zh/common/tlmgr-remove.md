# tlmgr remove

## English introduction

> Uninstall TeX Live packages.
> By default, removed packages will be backed up to `./tlpkg/backups` under the TL installation directory.
> More information: <https://www.tug.org/texlive/tlmgr.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Uninstall a TeX Live package:

`sudo tlmgr remove {{package}}`

- EN (no matching Chinese example): Simulate uninstalling a package without making any changes:

`tlmgr remove --dry-run {{package}}`

- EN (no matching Chinese example): Uninstall a package without its dependencies:

`sudo tlmgr remove --no-depends {{package}}`

- EN (no matching Chinese example): Uninstall a package and back it up to a specific directory:

`sudo tlmgr remove --backupdir {{path/to/directory}} {{package}}`

- EN (no matching Chinese example): Uninstall all of TeX Live, asking for confirmation:

`sudo tlmgr remove --all`
