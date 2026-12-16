# boltctl

## English introduction

> Control thunderbolt devices.
> More information: <https://manned.org/boltctl>.

## 中文介绍

> 控制雷电（thunderbolt）设备。
> 更多信息：<https://manned.org/boltctl>.

## Command examples

- EN: List connected (and authorized) devices:

`boltctl`

- 中文：列出已连接并授权的设备：

`boltctl`

- EN: List connected devices, including unauthorized ones:

`boltctl list`

- 中文：列出已连接的设备，且包含未授权的设备：

`boltctl list`

- EN: Authorize a device temporarily:

`boltctl authorize {{device_uuid}}`

- 中文：临时授权一个设备：

`boltctl authorize {{设备uuid}}`

- EN: Authorize and remember a device:

`boltctl enroll {{device_uuid}}`

- 中文：授权并记住一个设备：

`boltctl enroll {{设备uuid}}`

- EN: Revoke a previously authorized device:

`boltctl forget {{device_uuid}}`

- 中文：取消一个设备的授权：

`boltctl forget {{设备uuid}}`

- EN: Show more information about a device:

`boltctl info {{device_uuid}}`

- 中文：显示一个设备的详细信息：

`boltctl info {{设备uuid}}`
