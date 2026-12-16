# zramctl

## English introduction

> Setup and control zram devices.
> Use `mkfs` or `mkswap` to format zram devices to partitions.
> More information: <https://manned.org/zramctl>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Check if zram is enabled:

`lsmod | grep -i zram`

- EN (no matching Chinese example): Enable zram with a dynamic number of devices (use `zramctl` to configure devices further):

`sudo modprobe zram`

- EN (no matching Chinese example): Enable zram with exactly 2 devices:

`sudo modprobe zram num_devices={{2}}`

- EN (no matching Chinese example): Find and initialize the next free zram device to a 2 GB virtual drive using LZ4 compression:

`sudo zramctl --find --size {{2GB}} --algorithm {{lz4}}`

- EN (no matching Chinese example): List currently initialized devices:

`zramctl`
