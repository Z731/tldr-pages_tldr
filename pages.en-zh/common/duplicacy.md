# duplicacy

## English introduction

> A lock-free deduplication cloud backup tool.
> More information: <https://github.com/gilbertchen/duplicacy/wiki>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Use current directory as the repository, initialize a SFTP storage and encrypt the storage with a password:

`duplicacy init -e {{snapshot_id}} {{sftp://user@192.168.2.100/path/to/storage/}}`

- EN (no matching Chinese example): Save a snapshot of the repository to the default storage:

`duplicacy backup`

- EN (no matching Chinese example): List snapshots of current repository:

`duplicacy list`

- EN (no matching Chinese example): Restore the repository to a previously saved snapshot:

`duplicacy restore -r {{revision}}`

- EN (no matching Chinese example): Check the integrity of snapshots:

`duplicacy check`

- EN (no matching Chinese example): Add another storage to be used for the existing repository:

`duplicacy add {{storage_name}} {{snapshot_id}} {{storage_url}}`

- EN (no matching Chinese example): Prune a specific revision of snapshot:

`duplicacy prune -r {{revision}}`

- EN (no matching Chinese example): Prune revisions, keeping one revision every `n` days for all revisions older than `m` days:

`duplicacy prune -keep {{n:m}}`
