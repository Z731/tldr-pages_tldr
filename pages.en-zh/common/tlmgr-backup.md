# tlmgr backup

## English introduction

> Manage backups of TeX Live packages.
> The default backup directory is specified by the `backupdir` option, and can be obtained with `tlmgr option`.
> More information: <https://www.tug.org/texlive/tlmgr.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Make a backup of one or more packages:

`tlmgr backup {{package1 package2 ...}}`

- EN (no matching Chinese example): Make a backup of all packages:

`tlmgr backup --all`

- EN (no matching Chinese example): Make a backup to a custom directory:

`tlmgr backup {{package}} --backupdir {{path/to/backup_directory}}`

- EN (no matching Chinese example): Remove a backup of one or more packages:

`tlmgr backup clean {{package1 package2 ...}}`

- EN (no matching Chinese example): Remove all backups:

`tlmgr backup clean --all`
