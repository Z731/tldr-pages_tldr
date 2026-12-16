# adb shell

## English introduction

> Android Debug Bridge Shell: Run remote shell commands on an Android emulator instance or connected Android devices.
> More information: <https://developer.android.com/studio/command-line/adb>.

## 中文介绍

> 安卓调试桥-Shell: 运行安卓模拟器或者连接设备上的远程终端命令。
> 更多信息：<https://developer.android.com/studio/command-line/adb>.

## Command examples

- EN: Start a remote interactive shell on the emulator/device:

`adb shell`

- 中文：启动模拟器/设备上的远程终端：

`adb shell`

- EN: Get all the properties from emulator or device:

`adb shell getprop`

- 中文：获取模拟器/设备全部属性：

`adb shell getprop`

- EN: Revert all runtime permissions to their default:

`adb shell pm reset-permissions`

- 中文：重置所有运行时权限为它们的默认值：

`adb shell pm reset-permissions`

- EN: Revoke a dangerous permission for an application:

`adb shell pm revoke {{package}} {{permission}}`

- 中文：撤销一个应用的危险权限：

`adb shell pm revoke {{包名}} {{权限}}`

- EN: Trigger a key event:

`adb shell input keyevent {{keycode}}`

- 中文：触发一个键盘敲击事件：

`adb shell input keyevent {{键位码}}`

- EN: Clear the data of an application on an emulator or device:

`adb shell pm clear {{package}}`

- 中文：清除模拟器/设备上的数据：

`adb shell pm clear {{包名}}`

- EN: Start an activity on emulator/device:

`adb shell am start -n {{package}}/{{activity}}`

- 中文：启动模拟器/设备上的一个行为：

`adb shell am start -n {{包名}}/{{活动名}}`

- EN: Start the home activity on an emulator or device:

`adb shell am start -W -c android.intent.category.HOME -a android.intent.action.MAIN`

- 中文：启动模拟器/设备上的首页活动：

`adb shell am start -W -c android.intent.category.HOME -a android.intent.action.MAIN`
