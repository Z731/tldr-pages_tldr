# fsck

## English introduction

> Check the integrity of a filesystem or repair it. The filesystem should be unmounted at the time the command is run.
> It is a wrapper that calls `fsck_hfs`, `fsck_apfs`, `fsck_msdos`, `fsck_exfat`, and `fsck_udf` as needed.
> More information: <https://ss64.com/osx/fsck.html>.

## 中文介绍

> 检查或修复文件系统的完整性，运行命令时应卸载文件系统。
> 它是一个包装器，包含 `fsck_hfs`, `fsck_apfs`, `fsck_msdos`, `fsck_exfat`, `fsck_udf` 作为可选。
> 更多信息：<https://ss64.com/osx/fsck.html>.

## Command examples

- EN: Check filesystem `/dev/sdX`, reporting any damaged blocks:

`fsck {{/dev/sdX}}`

- 中文：检查文件系统 /dev/sda，报告损坏的块：

`fsck {{/dev/sda}}`

- EN: Check filesystem `/dev/sdX` only if it is clean, reporting any damaged blocks and interactively letting the user choose to repair each one:

`fsck -f {{/dev/sdX}}`

- 中文：仅当文件系统 /dev/sda 是干净的时才检查它，报告任何损坏的块并以交互方式让用户选择修复每个块：

`fsck -f {{/dev/sda}}`

- EN: Check filesystem `/dev/sdX` only if it is clean, reporting any damaged blocks and automatically repairing them:

`fsck -fy {{/dev/sdX}}`

- 中文：仅当文件系统 /dev/sda 干净时才检查它，报告任何损坏的块并自动修复它们：

`fsck -fy {{/dev/sda}}`

- EN: Check filesystem `/dev/sdX`, reporting whether it has been cleanly unmounted:

`fsck -q {{/dev/sdX}}`

- 中文：检查文件系统 /dev/sda, 报告是否已完全卸载：

`fsck -q {{/dev/sda}}`
