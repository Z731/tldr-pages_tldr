# pm

## English introduction

> Display information about apps on an Android device.
> More information: <https://developer.android.com/studio/command-line/adb#pm>.

## 中文介绍

> 显示关于 Android 设备上的应用程序的信息。
> 更多信息：<https://developer.android.com/studio/command-line/adb#pm>.

## Command examples

- EN: List all installed apps:

`pm list packages`

- 中文：打印所有已安装应用程序的列表：

`pm list packages`

- EN: List all installed system apps:

`pm list packages -s`

- 中文：打印所有已安装的系统应用程序的列表：

`pm list packages -s`

- EN: List all installed 3rd-Party apps:

`pm list packages -3`

- 中文：打印所有已安装的第三方应用程序的列表：

`pm list packages -3`

- EN: List apps matching specific keywords:

`pm list packages {{keyword1 keyword2 ...}}`

- 中文：打印与指定关键字匹配的应用程序列表：

`pm list packages {{关键词}}`

- EN: Display a path of the APK of a specific app:

`pm path {{app}}`

- 中文：打印指定应用的 APK 的路径：

`pm path {{应用名}}`
