# adb shell

## English

> Android Debug Bridge Shell: Run remote shell commands on an Android emulator instance or connected Android devices.
> More information: <https://developer.android.com/studio/command-line/adb>.

- Start a remote interactive shell on the emulator/device:

`adb shell`

- Get all the properties from emulator or device:

`adb shell getprop`

- Revert all runtime permissions to their default:

`adb shell pm reset-permissions`

- Revoke a dangerous permission for an application:

`adb shell pm revoke {{package}} {{permission}}`

- Trigger a key event:

`adb shell input keyevent {{keycode}}`

- Clear the data of an application on an emulator or device:

`adb shell pm clear {{package}}`

- Start an activity on emulator/device:

`adb shell am start -n {{package}}/{{activity}}`

- Start the home activity on an emulator or device:

`adb shell am start -W -c android.intent.category.HOME -a android.intent.action.MAIN`

## 中文

> 安卓调试桥-Shell: 运行安卓模拟器或者连接设备上的远程终端命令。
> 更多信息：<https://developer.android.com/studio/command-line/adb>.

- 启动模拟器/设备上的远程终端：

`adb shell`

- 获取模拟器/设备全部属性：

`adb shell getprop`

- 重置所有运行时权限为它们的默认值：

`adb shell pm reset-permissions`

- 撤销一个应用的危险权限：

`adb shell pm revoke {{包名}} {{权限}}`

- 触发一个键盘敲击事件：

`adb shell input keyevent {{键位码}}`

- 清除模拟器/设备上的数据：

`adb shell pm clear {{包名}}`

- 启动模拟器/设备上的一个行为：

`adb shell am start -n {{包名}}/{{活动名}}`

- 启动模拟器/设备上的首页活动：

`adb shell am start -W -c android.intent.category.HOME -a android.intent.action.MAIN`
