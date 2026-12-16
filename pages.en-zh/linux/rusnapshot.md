# rusnapshot

## English introduction

> BTRFS snapshotting utility written in Rust.
> More information: <https://github.com/Edu4rdSHL/rusnapshot>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a snapshot using a config file:

`sudo rusnapshot --config {{path/to/config.toml}} --cr`

- EN (no matching Chinese example): List created snapshots:

`sudo rusnapshot -c {{path/to/config.toml}} --list`

- EN (no matching Chinese example): Delete a snapshot by ID or the name of the snapshot:

`sudo rusnapshot -c {{path/to/config.toml}} --del --id {{snapshot_id}}`

- EN (no matching Chinese example): Delete all `hourly` snapshots:

`sudo rusnapshot -c {{path/to/config.toml}} --list --keep {{0}} --clean --kind {{hourly}}`

- EN (no matching Chinese example): Create a read-write snapshot:

`sudo rusnapshot -c {{path/to/config.toml}} --cr --rw`

- EN (no matching Chinese example): Restore a snapshot:

`sudo rusnapshot -c {{path/to/config.toml}} --id {{snapshot_id}} --restore`
