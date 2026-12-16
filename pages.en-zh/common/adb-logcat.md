# adb logcat

## English

> Dump a log of system messages.
> More information: <https://developer.android.com/studio/command-line/logcat>.

- Display system logs:

`adb logcat`

- Display lines that match a regular expression:

`adb logcat -e {{regular_expression}}`

- Display logs for a tag in a specific mode ([V]erbose, [D]ebug, [I]nfo, [W]arning, [E]rror, [F]atal, [S]ilent), filtering other tags:

`adb logcat {{tag}}:{{mode}} *:S`

- Display logs for React Native applications in [V]erbose mode [S]ilencing other tags:

`adb logcat ReactNative:V ReactNativeJS:V *:S`

- Display logs for all tags with priority level [W]arning and higher:

`adb logcat *:W`

- Color the log (usually use with filters):

`adb logcat -v color`

## 中文

> 转储系统消息日志。
> 更多信息：<https://developer.android.com/studio/command-line/logcat>.

- 显示系统日志：

`adb logcat`

- 显示符合正则表达式的行：

`adb logcat -e {{正则表达式}}`

- 显示特定优先级下（V：详细，D：调试，I：信息，W：警告，E：错误，F：严重错误，S：静默）标记的日志，过滤掉其他标记：

`adb logcat {{标记}}:{{最低优先级}} *:S`

- 在详细（V）模式下显示 React Native 应用程序的日志，静默（S）其他标记：

`adb logcat ReactNative:V ReactNativeJS:V *:S`

- 显示优先级为警告（W）及以上的所有标签的日志：

`adb logcat *:W`

- 给日志着色（通常与过滤器一起使用）:

`adb logcat -v color`
