# edquota

## English introduction

> Edit quotas for a user or group. By default it operates on all filesystems with quotas.
> Quota information is stored permanently in the `quota.user` and `quota.group` files in the root of the filesystem.
> More information: <https://manned.org/edquota>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Edit quota of the current user:

`edquota --user $(whoami)`

- EN (no matching Chinese example): Edit quota of a specific user:

`sudo edquota --user {{username}}`

- EN (no matching Chinese example): Edit quota for a group:

`sudo edquota --group {{group}}`

- EN (no matching Chinese example): Restrict operations to a given filesystem (by default edquota operates on all filesystems with quotas):

`sudo edquota --file-system {{filesystem}}`

- EN (no matching Chinese example): Edit the default grace period:

`sudo edquota -t`

- EN (no matching Chinese example): Duplicate a quota to other users:

`sudo edquota -p {{reference_user}} {{destination_user1}} {{destination_user2}}`
