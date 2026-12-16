# resize2fs

## English introduction

> Resize an ext2, ext3 or ext4 filesystem.
> Does not resize the underlying partition. The filesystem may have to be unmounted first, read the man page for more details.
> More information: <https://manned.org/resize2fs>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Automatically resize a filesystem:

`resize2fs {{/dev/sdXN}}`

- EN (no matching Chinese example): Resize the filesystem to a size of 40G, displaying a progress bar:

`resize2fs -p {{/dev/sdXN}} {{40G}}`

- EN (no matching Chinese example): Shrink the filesystem to its minimum possible size:

`resize2fs -M {{/dev/sdXN}}`
