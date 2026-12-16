# pmount

## English introduction

> Mount arbitrary hotpluggable devices as a normal user.
> More information: <https://manned.org/pmount>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Mount a device below `/media/` (using device as mount point):

`pmount {{/dev/to/block/device}}`

- EN (no matching Chinese example): Mount a device with a specific filesystem type to `/media/label`:

`pmount --type {{filesystem}} {{/dev/to/block/device}} {{label}}`

- EN (no matching Chinese example): Mount a CD-ROM (filesystem type ISO9660) in read-only mode:

`pmount --type {{iso9660}} --read-only {{/dev/cdrom}}`

- EN (no matching Chinese example): Mount an NTFS-formatted disk, forcing read-write access:

`pmount --type {{ntfs}} --read-write {{/dev/sdX}}`

- EN (no matching Chinese example): Display all mounted removable devices:

`pmount`
