# btrfs filesystem

## English

> Manage btrfs filesystems.
> More information: <https://btrfs.readthedocs.io/en/latest/btrfs-filesystem.html>.

- Show filesystem usage (optionally run as root to show detailed information):

`btrfs filesystem usage {{path/to/btrfs_mount}}`

- Show usage by individual devices:

`sudo btrfs filesystem show {{path/to/btrfs_mount}}`

- Defragment a single file on a btrfs filesystem (avoid while a deduplication agent is running):

`sudo btrfs filesystem defragment -v {{path/to/file}}`

- Defragment a directory recursively (does not cross subvolume boundaries):

`sudo btrfs filesystem defragment -v -r {{path/to/directory}}`

- Force syncing unwritten data blocks to disk(s):

`sudo btrfs filesystem sync {{path/to/btrfs_mount}}`

- Summarize disk usage for the files in a directory recursively:

`sudo btrfs filesystem du --summarize {{path/to/directory}}`

## 中文

> 管理 btrfs 文件系统。
> 更多信息：<https://btrfs.readthedocs.io/en/latest/btrfs-filesystem.html>.

- 显示文件系统使用情况（可以选择以 root 身份运行以显示详细信息）：

`btrfs filesystem usage {{指向挂载点的路径}}`

- 显示各个设备的使用情况：

`sudo btrfs filesystem show {{指向挂载点的路径}}`

- 对 btrfs 文件系统上的单个文件进行碎片整理（避免在运行数据去重的同时运行）：

`sudo btrfs filesystem defragment -v {{指向文件的路径}}`

- 递归对目录进行碎片整理（不跨越子卷边界）：

`sudo btrfs filesystem defragment -v -r {{指向目录的路径}}`

- 强制将未写入的数据块同步到磁盘：

`sudo btrfs filesystem sync {{指向挂载点的路径}}`

- 递归总结目录中文件的磁盘使用情况：

`sudo btrfs filesystem du --summarize {{指向目录的路径}}`
