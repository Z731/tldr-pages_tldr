# mdadm

## English introduction

> RAID management utility.
> More information: <https://manned.org/mdadm>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create array:

`sudo mdadm --create {{/dev/md/MyRAID}} --level {{raid_level}} --raid-devices {{number_of_disks}} {{/dev/sdXN}}`

- EN (no matching Chinese example): Stop array:

`sudo mdadm --stop {{/dev/md0}}`

- EN (no matching Chinese example): Mark disk as failed:

`sudo mdadm --fail {{/dev/md0}} {{/dev/sdXN}}`

- EN (no matching Chinese example): Remove disk:

`sudo mdadm --remove {{/dev/md0}} {{/dev/sdXN}}`

- EN (no matching Chinese example): Add disk to array:

`sudo mdadm --assemble {{/dev/md0}} {{/dev/sdXN}}`

- EN (no matching Chinese example): Show RAID info:

`sudo mdadm --detail {{/dev/md0}}`

- EN (no matching Chinese example): Reset disk by deleting RAID metadata:

`sudo mdadm --zero-superblock {{/dev/sdXN}}`
