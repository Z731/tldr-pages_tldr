# arp

## English introduction

> Show and manipulate your system's ARP cache.
> More information: <https://manned.org/arp>.

## 中文介绍

> 显示和操作系统的 ARP 缓存。
> 更多信息：<https://manned.org/arp>.

## Command examples

- EN: Show the current ARP table:

`arp -a`

- 中文：显示当前的 ARP 表：

`arp -a`

- EN: Clear the entire cache:

`sudo arp -a -d`

- 中文：清除整个缓存：

`sudo arp -a -d`

- EN: Delete a specific entry:

`arp -d {{address}}`

- 中文：删除特定条目：

`arp -d {{地址}}`

- EN: Create an entry in the ARP table:

`arp -s {{address}} {{mac_address}}`

- 中文：创建指定条目：

`arp -s {{地址}} {{MAC 地址}}`
