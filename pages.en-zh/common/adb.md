# adb

## English introduction

> Android Debug Bridge: communicate with an Android emulator instance or connected Android devices.
> Some subcommands such as `adb shell` have their own usage documentation.
> More information: <https://developer.android.com/studio/command-line/adb>.

## 中文介绍

> 安卓调试桥：与 Android 模拟器或已连接的 Android 设备通信。
> 此命令也有关于其子命令的文件，例如：`adb shell`.
> 更多信息：<https://developer.android.com/studio/command-line/adb>.

## Command examples

- EN: Check whether the adb server process is running and start it:

`adb start-server`

- 中文：检查 adb server 进程的是否在运行，并开启它：

`adb start-server`

- EN: Terminate the adb server process:

`adb kill-server`

- 中文：终止 adb server 进程：

`adb kill-server`

- EN: Start a remote shell in the target emulator/device instance:

`adb shell`

- 中文：在目标模拟器 / 设备实例上开启一个远程 shell：

`adb shell`

- EN: Push an Android application to an emulator/device:

`adb install -r {{path/to/file.apk}}`

- 中文：将 Android 应用程序推送到模拟器 / 设备：

`adb install -r {{路径/到/应用.apk}}`

- EN: Copy a file/directory from the target device:

`adb pull {{path/to/device_file_or_directory}} {{path/to/local_destination_directory}}`

- 中文：从目标设备上拷贝一个文件 / 目录到本地：

`adb pull {{路径/到/设备的文件或目录}} {{路径/到/本地上的目录}}`

- EN: Copy a file/directory to the target device:

`adb push {{path/to/local_file_or_directory}} {{path/to/device_destination_directory}}`

- 中文：从本地拷贝一个文件 / 目录到目标设备：

`adb push {{路径/到/本地文件或目录}} {{路径/到/设备上的目录}}`

- EN: Get a list of connected devices:

`adb devices`

- 中文：列出已连接的设备：

`adb devices`
