# eject

## English introduction

> Eject cds, floppy disks and tape drives.
> More information: <https://manned.org/eject>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display the default device:

`eject -d`

- EN (no matching Chinese example): Eject the default device:

`eject`

- EN (no matching Chinese example): Eject a specific device (the default order is cd-rom, scsi, floppy and tape):

`eject {{/dev/cdrom}}`

- EN (no matching Chinese example): Toggle whether a device's tray is open or closed:

`eject -T {{/dev/cdrom}}`

- EN (no matching Chinese example): Eject a cd drive:

`eject -r {{/dev/cdrom}}`

- EN (no matching Chinese example): Eject a floppy drive:

`eject -f {{/mnt/floppy}}`

- EN (no matching Chinese example): Eject a tape drive:

`eject -q {{/mnt/tape}}`
