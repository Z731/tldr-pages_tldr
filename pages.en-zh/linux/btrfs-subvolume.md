# btrfs subvolume

## English introduction

> Manage btrfs subvolumes and snapshots.
> More information: <https://btrfs.readthedocs.io/en/latest/btrfs-subvolume.html>.

## 中文介绍

> 管理 btrfs 子卷和快照。
> 更多信息：<https://btrfs.readthedocs.io/en/latest/btrfs-subvolume.html>.

## Command examples

- EN: Create a new empty subvolume:

`sudo btrfs subvolume create {{path/to/new_subvolume}}`

- 中文：创建一个新的空子卷：

`sudo btrfs subvolume create {{指向新子卷的路径}}`

- EN: List all subvolumes and snapshots in the specified filesystem:

`sudo btrfs subvolume list {{path/to/btrfs_filesystem}}`

- 中文：列出指定文件系统中的所有子卷和快照：

`sudo btrfs subvolume list {{指向 btrfs 文件系统的路径}}`

- EN: Delete a subvolume:

`sudo btrfs subvolume delete {{path/to/subvolume}}`

- 中文：删除一个子卷：

`sudo btrfs subvolume delete {{指向子卷的路径}}`

- EN: Create a read-only snapshot of an existing subvolume:

`sudo btrfs subvolume snapshot -r {{path/to/source_subvolume}} {{path/to/target}}`

- 中文：创建现有子卷的只读快照：

`sudo btrfs subvolume snapshot -r {{指向源子卷的路径}} {{指向目标的路径}}`

- EN: Create a read-write snapshot of an existing subvolume:

`sudo btrfs subvolume snapshot {{path/to/source_subvolume}} {{path/to/target}}`

- 中文：创建现有子卷的读写快照：

`sudo btrfs subvolume snapshot {{指向源子卷的路径}} {{指向目标的路径}}`

- EN: Show detailed information about a subvolume:

`sudo btrfs subvolume show {{path/to/subvolume}}`

- 中文：显示有关子卷的详细信息：

`sudo btrfs subvolume show {{指向子卷的路径}}`
