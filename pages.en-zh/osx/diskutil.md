# diskutil

## English introduction

> Utility to manage local disks and volumes.
> More information: <https://ss64.com/osx/diskutil.html>.

## 中文介绍

> 用于管理本地磁盘和卷的实用程序。
> 更多信息：<https://ss64.com/osx/diskutil.html>.

## Command examples

- EN: List all currently available disks, partitions and mounted volumes:

`diskutil list`

- 中文：列出所有当前可用的磁盘、分区和已装入的卷：

`diskutil list`

- EN: Repair the filesystem data structures of a volume:

`diskutil repairVolume {{/dev/diskX}}`

- 中文：修复卷的文件系统数据结构：

`diskutil repairVolume {{目标卷文件}}`

- EN: Unmount a volume:

`diskutil unmountDisk {{/dev/diskX}}`

- 中文：卸载卷：

`diskutil unmountDisk {{目标卷文件}}`

- EN: Eject a CD/DVD (unmount first):

`diskutil eject {{/dev/disk1}}`

- 中文：弹出 CD/DVD（先卸载）：

`diskutil eject {{/dev/ 光驱文件名}}`
