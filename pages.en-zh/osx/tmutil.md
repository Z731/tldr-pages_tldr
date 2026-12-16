# tmutil

## English introduction

> Utility for managing Time Machine backups. Most verbs require root privileges.
> More information: <https://ss64.com/osx/tmutil.html>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Set an HFS+ drive as the backup destination:

`sudo tmutil setdestination {{path/to/disk_mount_point}}`

- EN (no matching Chinese example): Set an APF share or SMB share as the backup destination:

`sudo tmutil setdestination "{{protocol://user[:password]@host/share}}"`

- EN (no matching Chinese example): Append the given destination to the list of destinations:

`sudo tmutil setdestination -a {{destination}}`

- EN (no matching Chinese example): Enable automatic backups:

`sudo tmutil enable`

- EN (no matching Chinese example): Disable automatic backups:

`sudo tmutil disable`

- EN (no matching Chinese example): Start a backup, if one is not running already, and release control of the shell:

`sudo tmutil startbackup`

- EN (no matching Chinese example): Start a backup and block until the backup is finished:

`sudo tmutil startbackup -b`

- EN (no matching Chinese example): Stop a backup:

`sudo tmutil stopbackup`
