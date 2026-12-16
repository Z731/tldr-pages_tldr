# restic

## English introduction

> A backup program that aims to be fast, secure and efficient.
> More information: <https://restic.net>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Initialize a backup repository in the specified local directory:

`restic init --repo {{path/to/repository}}`

- EN (no matching Chinese example): Backup a directory to the repository:

`restic --repo {{path/to/repository}} backup {{path/to/directory}}`

- EN (no matching Chinese example): Show backup snapshots currently stored in the repository:

`restic --repo {{path/to/repository}} snapshots`

- EN (no matching Chinese example): Restore a specific backup snapshot to a target directory:

`restic --repo {{path/to/repository}} restore {{latest|snapshot_id}} --target {{path/to/target}}`

- EN (no matching Chinese example): Restore a specific path from a specific backup to a target directory:

`restic --repo {{path/to/repository}} restore {{snapshot_id}} --target {{path/to/target}} --include {{path/to/restore}}`

- EN (no matching Chinese example): Clean up the repository and keep only the most recent snapshot of each unique backup:

`restic forget --keep-last 1 --prune`
