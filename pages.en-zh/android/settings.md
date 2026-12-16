# settings

## English introduction

> Get information about the Android OS.
> More information: <https://adbinstaller.com/commands/adb-shell-settings-5b670d5ee7958178a2955536>.

## 中文介绍

> 获取关于 Android OS 的信息。
> 更多信息：<https://adbinstaller.com/commands/adb-shell-settings-5b670d5ee7958178a2955536>.

## Command examples

- EN: Display a list of settings in the `global` namespace:

`settings list {{global}}`

- 中文：在 `全局` 命名空间中显示环境变量列表：

`settings list {{global}}`

- EN: Get a value of a specific setting:

`settings get {{global}} {{airplane_mode_on}}`

- 中文：获取指定环境变量的值：

`settings get {{global}} {{airplane_mode_on}}`

- EN: Set a specific value of a setting:

`settings put {{system}} {{screen_brightness}} {{42}}`

- 中文：设置指定环境变量的值：

`settings put {{system}} {{screen_brightness}} {{42}}`

- EN: Delete a specific setting:

`settings delete {{secure}} {{screensaver_enabled}}`

- 中文：删除指定环境变量：

`settings delete {{secure}} {{screensaver_enabled}}`
