# adb reverse

## English introduction

> Android Debug Bridge Reverse: reverse socket connections from an Android emulator instance or connected Android devices.
> More information: <https://developer.android.com/studio/command-line/adb>.

## 中文介绍

> 安卓调试桥-反射： 反向映射安卓模拟器实例或者已连接的实体设备的套接字连接。
> 更多信息：<https://developer.android.com/studio/command-line/adb>.

## Command examples

- EN: List all reverse socket connections from emulators and devices:

`adb reverse --list`

- 中文：列出所有来自模拟器和设备的映射连接：

`adb reverse --list`

- EN: Reverse a TCP port from an emulator or device to localhost:

`adb reverse tcp:{{remote_port}} tcp:{{local_port}}`

- 中文：将 TCP 端口从安卓模拟器或设备中映射到 localhost：

`adb reverse tcp:{{远程端口}} tcp:{{本地端口}}`

- EN: Remove a reverse socket connections from an emulator or device:

`adb reverse --remove tcp:{{remote_port}}`

- 中文：从安卓模拟器或设备移除一个反向 socket 连接：

`adb reverse --remove tcp:{{远程端口}}`

- EN: Remove all reverse socket connections from all emulators and devices:

`adb reverse --remove-all`

- 中文：从安卓模拟器或设备移除所有反向 socket 连接：

`adb reverse --remove-all`
