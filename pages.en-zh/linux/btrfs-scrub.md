# btrfs scrub

## English

> Scrub btrfs filesystems to verify data integrity.
> It is recommended to run a scrub once a month.
> More information: <https://btrfs.readthedocs.io/en/latest/btrfs-scrub.html>.

- Start a scrub:

`sudo btrfs scrub start {{path/to/btrfs_mount}}`

- Show the status of an ongoing or last completed scrub:

`sudo btrfs scrub status {{path/to/btrfs_mount}}`

- Cancel an ongoing scrub:

`sudo btrfs scrub cancel {{path/to/btrfs_mount}}`

- Resume a previously cancelled scrub:

`sudo btrfs scrub resume {{path/to/btrfs_mount}}`

- Start a scrub, but wait until the scrub finishes before exiting:

`sudo btrfs scrub start -B {{path/to/btrfs_mount}}`

- Start a scrub in quiet mode (does not print errors or statistics):

`sudo btrfs scrub start -q {{path/to/btrfs_mount}}`

## 中文

> 清理 btrfs 文件系统以验证数据完整性。
> 建议每月运行一次 scrub.
> 更多信息：<https://btrfs.readthedocs.io/en/latest/btrfs-scrub.html>.

- 开始 scrub：

`sudo btrfs scrub start {{指向挂载点的路径}}`

- 显示正在进行或上次完成的 scrub 的状态：

`sudo btrfs scrub status {{指向挂载点的路径}}`

- 取消正在进行的 scrub：

`sudo btrfs scrub cancel {{指向挂载点的路径}}`

- 恢复先前取消的 scrub：

`sudo btrfs scrub resume {{指向挂载点的路径}}`

- 开始擦洗，但要等到 scrub 完成后才能退出：

`sudo btrfs scrub start -B {{指向挂载点的路径}}`

- 在安静模式下启动 scrub（不打印错误或统计信息）：

`sudo btrfs scrub start -q {{指向挂载点的路径}}`
