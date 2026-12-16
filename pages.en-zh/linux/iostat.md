# iostat

## English introduction

> Report statistics for devices and partitions.
> More information: <https://manned.org/iostat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display a report of CPU and disk statistics since system startup:

`iostat`

- EN (no matching Chinese example): Display a report of CPU and disk statistics with units converted to megabytes:

`iostat -m`

- EN (no matching Chinese example): Display CPU statistics:

`iostat -c`

- EN (no matching Chinese example): Display disk statistics with disk names (including LVM):

`iostat -N`

- EN (no matching Chinese example): Display extended disk statistics with disk names for device "sda":

`iostat -xN {{sda}}`

- EN (no matching Chinese example): Display incremental reports of CPU and disk statistics every 2 seconds:

`iostat {{2}}`
