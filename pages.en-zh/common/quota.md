# quota

## English introduction

> Display users' disk space usage and allocated limits.
> More information: <https://manned.org/quota>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Show disk quotas in human-readable units for the current user:

`quota -s`

- EN (no matching Chinese example): Verbose output (also display quotas on filesystems where no storage is allocated):

`quota -v`

- EN (no matching Chinese example): Quiet output (only display quotas on filesystems where usage is over quota):

`quota -q`

- EN (no matching Chinese example): Print quotas for the groups of which the current user is a member:

`quota -g`

- EN (no matching Chinese example): Show disk quotas for another user:

`sudo quota -u {{username}}`
