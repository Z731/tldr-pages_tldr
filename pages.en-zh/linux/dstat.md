# dstat

## English introduction

> Versatile tool for generating system resource statistics.
> More information: <https://dag.wieers.com/home-made/dstat>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Display CPU, disk, net, paging and system statistics:

`dstat`

- EN (no matching Chinese example): Display statistics every 5 seconds and 4 updates only:

`dstat {{5}} {{4}}`

- EN (no matching Chinese example): Display CPU and memory statistics only:

`dstat --cpu --mem`

- EN (no matching Chinese example): List all available dstat plugins:

`dstat --list`

- EN (no matching Chinese example): Display the process using the most memory and most CPU:

`dstat --top-mem --top-cpu`

- EN (no matching Chinese example): Display battery percentage and remaining battery time:

`dstat --battery --battery-remain`
