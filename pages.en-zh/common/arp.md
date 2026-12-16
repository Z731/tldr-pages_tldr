# arp

## English

> Show and manipulate your system's ARP cache.
> More information: <https://manned.org/arp>.

- Show the current ARP table:

`arp -a`

- Clear the entire cache:

`sudo arp -a -d`

- Delete a specific entry:

`arp -d {{address}}`

- Create an entry in the ARP table:

`arp -s {{address}} {{mac_address}}`

## 中文

> 显示和操作系统的 ARP 缓存。
> 更多信息：<https://manned.org/arp>.

- 显示当前的 ARP 表：

`arp -a`

- 清除整个缓存：

`sudo arp -a -d`

- 删除特定条目：

`arp -d {{地址}}`

- 创建指定条目：

`arp -s {{地址}} {{MAC 地址}}`
