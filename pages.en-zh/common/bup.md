# bup

## English introduction

> Backup system based on the Git packfile format, providing incremental saves and global deduplication.
> More information: <https://github.com/bup/bup>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize a backup repository in the specified local directory:

`bup -d {{path/to/repository}} init`

- EN (no matching Chinese example): Prepare a given directory before taking a backup:

`bup -d {{path/to/repository}} index {{path/to/directory}}`

- EN (no matching Chinese example): Backup a directory to the repository:

`bup -d {{path/to/repository}} save -n {{backup_name}} {{path/to/directory}}`

- EN (no matching Chinese example): Show the backup snapshots currently stored in the repository:

`bup -d {{path/to/repository}} ls`

- EN (no matching Chinese example): Restore a specific backup snapshot to a target directory:

`bup -d {{path/to/repository}} restore -C {{path/to/target_directory}} {{backup_name}}`
