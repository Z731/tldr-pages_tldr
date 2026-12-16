# diskutil

## English

> Utility to manage local disks and volumes.
> More information: <https://ss64.com/osx/diskutil.html>.

- List all currently available disks, partitions and mounted volumes:

`diskutil list`

- Repair the filesystem data structures of a volume:

`diskutil repairVolume {{/dev/diskX}}`

- Unmount a volume:

`diskutil unmountDisk {{/dev/diskX}}`

- Eject a CD/DVD (unmount first):

`diskutil eject {{/dev/disk1}}`

## 中文

> 用于管理本地磁盘和卷的实用程序。
> 更多信息：<https://ss64.com/osx/diskutil.html>.

- 列出所有当前可用的磁盘、分区和已装入的卷：

`diskutil list`

- 修复卷的文件系统数据结构：

`diskutil repairVolume {{目标卷文件}}`

- 卸载卷：

`diskutil unmountDisk {{目标卷文件}}`

- 弹出 CD/DVD（先卸载）：

`diskutil eject {{/dev/ 光驱文件名}}`
