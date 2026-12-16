# tlmgr restore

## English introduction

> Restore package backups created with `tlmgr backup`.
> The default backup directory is specified by the `backupdir` option, and can be obtained with `tlmgr option`.
> More information: <https://www.tug.org/texlive/tlmgr.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): List all available backup revisions for all packages:

`tlmgr restore`

- EN (no matching Chinese example): List all available backup revisions for a specific package:

`tlmgr restore {{package}}`

- EN (no matching Chinese example): Restore a specific revision of a specific package:

`tlmgr restore {{package}} {{revision}}`

- EN (no matching Chinese example): Restore the latest revision of all backed-up packages:

`tlmgr restore --all`

- EN (no matching Chinese example): Restore a package from a custom backup directory:

`tlmgr restore {{package}} {{revision}} --backupdir {{path/to/backup_directory}}`

- EN (no matching Chinese example): Perform a dry-run and print all taken actions without making them:

`tlmgr restore --dry-run {{package}} {{revision}}`
