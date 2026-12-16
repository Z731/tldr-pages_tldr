# e2fsck

## English introduction

> Check a Linux ext2/ext3/ext4 filesystem. The partition should be unmounted.
> More information: <https://manned.org/e2fsck>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check filesystem, reporting any damaged blocks:

`sudo e2fsck {{/dev/sdXN}}`

- EN (no matching Chinese example): Check filesystem and automatically repair any damaged blocks:

`sudo e2fsck -p {{/dev/sdXN}}`

- EN (no matching Chinese example): Check filesystem in read only mode:

`sudo e2fsck -c {{/dev/sdXN}}`

- EN (no matching Chinese example): Perform an exhaustive, non-destructive read-write test for bad blocks and blacklist them:

`sudo e2fsck -fccky {{/dev/sdXN}}`
