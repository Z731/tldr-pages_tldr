# quotacheck

## English introduction

> Scan a filesystem for disk usage; create, check and repair quota files.
> It is best to run quota check with quotas turned off to prevent damage or loss to quota files.
> More information: <https://manned.org/quotacheck>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check quotas on all mounted non-NFS filesystems:

`sudo quotacheck --all`

- EN (no matching Chinese example): Force check even if quotas are enabled (this can cause damage or loss to quota files):

`sudo quotacheck --force {{mountpoint}}`

- EN (no matching Chinese example): Check quotas on a given filesystem in debug mode:

`sudo quotacheck --debug {{mountpoint}}`

- EN (no matching Chinese example): Check quotas on a given filesystem, displaying the progress:

`sudo quotacheck --verbose {{mountpoint}}`

- EN (no matching Chinese example): Check user quotas:

`sudo quotacheck --user {{user}} {{mountpoint}}`

- EN (no matching Chinese example): Check group quotas:

`sudo quotacheck --group {{group}} {{mountpoint}}`
