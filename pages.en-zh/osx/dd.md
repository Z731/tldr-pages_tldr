# dd

## English introduction

> Convert and copy a file.
> More information: <https://keith.github.io/xcode-man-pages/dd.1.html>.

## 中文介绍

> 转换并复制文件。
> 更多信息：<https://ss64.com/osx/dd.html>.

## Command examples

- EN (no matching Chinese example): Make a bootable USB drive from an isohybrid file (such like `archlinux-xxx.iso`) and show the progress:

`dd if={{path/to/file.iso}} of={{/dev/usb_drive}} status=progress`

- EN (no matching Chinese example): Clone a drive to another drive with 4 MB block, ignore error and show the progress:

`dd if={{/dev/source_drive}} of={{/dev/dest_drive}} bs={{4m}} conv={{noerror}} status=progress`

- 中文（无匹配英文示例）：从 isohybrid 文件（如 archlinux-xxx.iso）制作可用于引导系统启动的 USB 驱动器：

`dd if={{文件.iso}} of=/dev/{{usb 设备}}`

- 中文（无匹配英文示例）：将驱动器克隆到具有 4MB 块的另一个驱动器并忽略错误：

`dd if=/dev/{{源设备}} of=/dev/{{目标设备}} bs=4m conv=noerror`

- EN: Generate a file of 100 random bytes by using kernel random driver:

`dd if=/dev/urandom of={{path/to/random_file}} bs={{100}} count={{1}}`

- 中文：使用内核随机驱动程序生成 100 个随机字节的文件：

`dd if=/dev/urandom of={{目标驱动器，接收随机数据文件名}} bs=100 count=1`

- EN: Benchmark the write performance of a disk:

`dd if=/dev/zero of={{path/to/file_1GB}} bs={{1024}} count={{1000000}}`

- 中文：对磁盘的写入性能进行基准测试：

`dd if=/dev/zero of={{1GB 的文件名}} bs=1024 count=1000000`

- EN (no matching Chinese example): Generate a system backup into an IMG file and show the progress:

`dd if=/dev/{{drive_device}} of={{path/to/file.img}} status=progress`

- EN (no matching Chinese example): Restore a drive from an IMG file and show the progress:

`dd if={{path/to/file.img}} of={{/dev/drive_device}} status=progress`

- EN (no matching Chinese example): Check the progress of an ongoing dd operation (run this command from another shell):

`kill -USR1 $(pgrep ^dd)`
