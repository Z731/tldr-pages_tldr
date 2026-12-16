# date

## English introduction

> Set or display the system date.
> More information: <https://ss64.com/osx/date.html>.

## 中文介绍

> 设置或显示系统日期。
> 更多信息：<https://ss64.com/osx/date.html>.

## Command examples

- EN (no matching Chinese example): Display the current date using the default locale's format:

`date +%c`

- 中文（无匹配英文示例）：使用默认区域设置的格式显示当前日期：

`date +"%c"`

- EN: Display the current date in UTC and ISO 8601 format:

`date -u +%Y-%m-%dT%H:%M:%SZ`

- 中文：以 UTC 和 ISO 8601 格式显示当前日期：

`date -u +"%Y-%m-%dT%H:%M:%SZ"`

- EN: Display the current date as a Unix timestamp (seconds since the Unix epoch):

`date +%s`

- 中文：将当前日期显示为 unix 时间戳（自 1970-01-01 00:00:00 以来的秒数）：

`date +%s`

- EN: Display a specific date (represented as a Unix timestamp) using the default format:

`date -r 1473305798`

- 中文：使用默认格式显示特定日期（格式化指定 UNIX 时间戳）：

`date -r 1473305798`
