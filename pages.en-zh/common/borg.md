# borg

## English introduction

> Deduplicating backup tool.
> Creates local or remote backups that are mountable as filesystems.
> More information: <https://borgbackup.readthedocs.io/en/stable/usage/general.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize a (local) repository:

`borg init {{path/to/repo_directory}}`

- EN (no matching Chinese example): Backup a directory into the repository, creating an archive called "Monday":

`borg create --progress {{path/to/repo_directory}}::{{Monday}} {{path/to/source_directory}}`

- EN (no matching Chinese example): List all archives in a repository:

`borg list {{path/to/repo_directory}}`

- EN (no matching Chinese example): Extract a specific directory from the "Monday" archive in a remote repository, excluding all `*.ext` files:

`borg extract {{user}}@{{host}}:{{path/to/repo_directory}}::{{Monday}} {{path/to/target_directory}} --exclude '{{*.ext}}'`

- EN (no matching Chinese example): Prune a repository by deleting all archives older than 7 days, listing changes:

`borg prune --keep-within {{7d}} --list {{path/to/repo_directory}}`

- EN (no matching Chinese example): Mount a repository as a FUSE filesystem:

`borg mount {{path/to/repo_directory}}::{{Monday}} {{path/to/mountpoint}}`

- EN (no matching Chinese example): Display help on creating archives:

`borg create --help`
