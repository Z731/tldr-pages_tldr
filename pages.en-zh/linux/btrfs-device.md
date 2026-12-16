# btrfs device

## English introduction

> Manage devices in a btrfs filesystem.
> More information: <https://btrfs.readthedocs.io/en/latest/btrfs-device.html>.

## 中文介绍

> 管理 btrfs 文件系统中的设备。
> 更多信息：<https://btrfs.readthedocs.io/en/latest/btrfs-device.html>.

## Command examples

- EN: Add one or more devices to a btrfs filesystem:

`sudo btrfs device add {{path/to/block_device1}} [{{path/to/block_device2}}] {{path/to/btrfs_filesystem}}`

- 中文：将一个或多个设备添加到 btrfs 文件系统中：

`sudo btrfs device add {{指向设备1的路径}} [{{指向设备2的路径}}] {{指向 btrfs 文件系统的路径}}`

- EN: Remove a device from a btrfs filesystem:

`sudo btrfs device remove {{path/to/device|device_id}} [{{...}}]`

- 中文：从 btrfs 文件系统中删除设备：

`sudo btrfs device remove {{指向设备的路径|设备 ID}} [{{...}}]`

- EN: Display error statistics:

`sudo btrfs device stats {{path/to/btrfs_filesystem}}`

- 中文：显示错误统计：

`sudo btrfs device stats {{指向 btrfs 文件系统的路径}}`

- EN: Scan all disks and inform the kernel of all detected btrfs filesystems:

`sudo btrfs device scan --all-devices`

- 中文：扫描所有磁盘并将所有检测到的 btrfs 文件系统通知内核：

`sudo btrfs device scan --all-devices`

- EN: Display detailed per-disk allocation statistics:

`sudo btrfs device usage {{path/to/btrfs_filesystem}}`

- 中文：显示详细的每个磁盘的空间分配统计信息：

`sudo btrfs device usage {{指向 btrfs 文件系统的路径}}`
