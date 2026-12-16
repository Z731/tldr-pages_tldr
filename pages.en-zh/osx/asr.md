# asr

## English introduction

> Restore (copy) a disk image onto a volume.
> The command name stands for Apple Software Restore.
> More information: <https://www.unix.com/man-page/osx/8/asr/>.

## 中文介绍

> 将磁盘映像还原（复制）到卷上。
> 命令名称是 Apple Software Restore 的缩写。
> 更多信息：<https://www.unix.com/man-page/osx/8/asr/>.

## Command examples

- EN: Restore a disk image to a target volume:

`sudo asr restore --source {{image_name}}.dmg --target {{path/to/volume}}`

- 中文：将磁盘映像复制到目标卷：

`sudo asr restore --source {{映像名}}.dmg --target {{卷路径}}`

- EN: Erase the target volume before restoring:

`sudo asr restore --source {{image_name}}.dmg --target {{path/to/volume}} --erase`

- 中文：在复制之前擦除目标卷：

`sudo asr restore --source {{映像名}}.dmg --target {{卷路径}} --erase`

- EN: Skip verification after restoring:

`sudo asr restore --source {{image_name}}.dmg --target {{path/to/volume}} --noverify`

- 中文：恢复后跳过验证步骤：

`sudo asr restore --source {{映像名}}.dmg --target {{卷路径}} --noverify`

- EN: Clone volumes without the use of an intermediate disk image:

`sudo asr restore --source {{path/to/volume}} --target {{path/to/cloned_volume}}`

- 中文：不使用中间磁盘映像直接复制卷中的数据：

`sudo asr restore --source {{卷路径}} --target {{复制卷路径}}`
