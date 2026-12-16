# blkdiscard

## English

> Discards device sectors on storage devices. Useful for SSDs.
> More information: <https://manned.org/blkdiscard>.

- Discard all sectors on a device, removing all data:

`blkdiscard /dev/{{device}}`

- Securely discard all blocks on a device, removing all data:

`blkdiscard --secure /dev/{{device}}`

- Discard the first 100 MB of a device:

`blkdiscard --length {{100MB}} /dev/{{device}}`

## 中文

> 丢弃存储设备上的设备扇区。对 SSD 有用。
> 更多信息：<https://manned.org/blkdiscard>.

- 丢弃设备上的所有扇区，删除所有数据：

`blkdiscard /dev/{{设备名}}`

- 安全地丢弃设备上的所有块，删除所有数据：

`blkdiscard --secure /dev/{{设备名}}`

- 丢弃设备的前 100 MB：

`blkdiscard --length {{100MB}} /dev/{{设备名}}`
