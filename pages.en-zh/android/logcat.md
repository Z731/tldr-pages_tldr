# logcat

## English introduction

> Dump a log of system messages, including stack traces when an error occurred, and information messages logged by applications.
> More information: <https://developer.android.com/studio/command-line/logcat>.

## 中文介绍

> 转储系统消息日志。
> 更多信息：<https://developer.android.com/studio/command-line/logcat>.

## Command examples

- EN: Display system logs:

`logcat`

- 中文：显示系统日志：

`logcat`

- EN: Write system logs to a file:

`logcat -f {{path/to/file}}`

- 中文：将系统日志写入文件：

`logcat -f {{文件路径}}`

- EN: Display lines that match a regular expression:

`logcat --regex {{regular_expression}}`

- 中文：显示与正则表达式匹配的行：

`logcat --regex {{正则表达式}}`
