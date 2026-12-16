# input

## English introduction

> Send event codes or touchscreen gestures to an Android device.
> This command can only be used through `adb shell`.
> More information: <https://developer.android.com/reference/android/view/KeyEvent.html#constants_1>.

## 中文介绍

> 将事件代码或触摸屏手势发送到 Android 设备。
> 此命令只能通过 `adb shell` 使用。
> 更多信息：<https://developer.android.com/reference/android/view/KeyEvent.html#constants_1>.

## Command examples

- EN: Send an event code for a single character to an Android device:

`input keyevent {{event_code}}`

- 中文：将单个字符的事件代码发送到 Android 设备：

`input keyevent {{event_code}}`

- EN: Send a text to an Android device (`%s` represents spaces):

`input text "{{text}}"`

- 中文：将文本发送到 Android 设备（`%s` 代表空格）：

`input text "{{text}}"`

- EN: Send a single tap to an Android device:

`input tap {{x_pos}} {{y_pos}}`

- 中文：将轻触发送到 Android 设备：

`input tap {{x_pos}} {{y_pos}}`

- EN: Send a swipe gesture to an Android device:

`input swipe {{x_start}} {{y_start}} {{x_end}} {{y_end}} {{duration_in_ms}}`

- 中文：将滑动手势发送到 Android 设备：

`input swipe {{x_start}} {{y_start}} {{x_end}} {{y_end}} {{duration_in_ms}}`

- EN: Send a long press to an Android device using a swipe gesture:

`input swipe {{x_pos}} {{y_pos}} {{x_pos}} {{y_pos}} {{duration_in_ms}}`

- 中文：使用滑动手势将长按发送到 Android 设备：

`input swipe {{x_pos}} {{y_pos}} {{x_pos}} {{y_pos}} {{duration_in_ms}}`
