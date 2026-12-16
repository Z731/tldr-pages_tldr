# brctl

## English introduction

> Ethernet bridge administration.
> More information: <https://manned.org/brctl>.

## 中文介绍

> 以太网桥管理。
> 更多信息：<https://manned.org/brctl>.

## Command examples

- EN: Show a list with information about currently existing Ethernet bridges:

`sudo brctl show`

- 中文：显示有关当前现有以太网网桥信息的列表：

`sudo brctl show`

- EN: Create a new Ethernet bridge interface:

`sudo brctl add {{bridge_name}}`

- 中文：创建新的以太网桥接接口：

`sudo brctl add {{网桥名}}`

- EN: Delete an existing Ethernet bridge interface:

`sudo brctl del {{bridge_name}}`

- 中文：删除一个已存在的以太网桥接接口：

`sudo brctl del {{网桥名}}`

- EN: Add an interface to an existing bridge:

`sudo brctl addif {{bridge_name}} {{interface_name}}`

- 中文：向现有网桥添加接口：

`sudo brctl addif {{网桥名}} {{接口名}}`

- EN: Remove an interface from an existing bridge:

`sudo brctl delif {{bridge_name}} {{interface_name}}`

- 中文：从现有网桥中删除接口：

`sudo brctl delif {{网桥名}} {{接口名}}`
