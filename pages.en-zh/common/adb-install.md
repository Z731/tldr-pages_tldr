# adb install

## English introduction

> Android Debug Bridge Install: Push packages to an Android emulator instance or connected Android devices.
> More information: <https://developer.android.com/studio/command-line/adb>.

## 中文介绍

> 安卓调试桥 -Install: 将应用安装包推送到 Android 模拟器或已连接的安卓设备。
> 更多信息：<https://developer.android.com/studio/command-line/adb>.

## Command examples

- EN: Push an Android application to an emulator/device:

`adb install {{path/to/file.apk}}`

- 中文：向模拟器/设备推送安卓 app：

`adb install {{路径/到/应用.apk}}`

- EN: Push an Android application to a specific emulator/device (overrides `$ANDROID_SERIAL`):

`adb -s {{serial_number}} install {{path/to/file.apk}}`

- 中文：向特定的模拟器/设备推送安卓 app（覆盖 `$ANDROID_SERIAL`）：

`adb -s {{序列号}} install {{路径/到/应用.apk}}`

- EN: Reinstall an existing app, keeping its data:

`adb install -r {{path/to/file.apk}}`

- 中文：重装 app, 保持原有数据：

`adb install -r {{路径/到/应用.apk}}`

- EN: Push an Android application allowing version code downgrade (debuggable packages only):

`adb install -d {{path/to/file.apk}}`

- 中文：推送一个允许版本代码降级的安卓 app（仅适用于可调试的软件包）：

`adb install -d {{路径/到/应用.apk}}`

- EN: Grant all permissions listed in the app manifest:

`adb install -g {{path/to/file.apk}}`

- 中文：授予 app manifest 中列举的所有权限许可：

`adb install -g {{路径/到/应用.apk}}`

- EN: Quickly update an installed package by only updating the parts of the APK that changed:

`adb install --fastdeploy {{path/to/file.apk}}`

- 中文：快速部署模式，仅更新 APK 更改过的部分：

`adb install --fastdeploy {{路径/到/应用.apk}}`
