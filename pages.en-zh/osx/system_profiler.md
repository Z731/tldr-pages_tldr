# system_profiler

## English introduction

> Report system hardware and software configuration.
> More information: <https://ss64.com/osx/system_profiler.html>.

## 中文介绍

> 报告系统硬件和软件配置。
> 更多信息：<https://ss64.com/osx/system_profiler.html>.

## Command examples

- EN: Display a full system profiler report which can be opened by System Profiler.app:

`system_profiler -xml > MyReport.spx`

- 中文：显示可由 System Profiler.app 打开的完整系统资源报告：

`system_profiler -xml > MyReport.spx`

- EN: Display a hardware overview (Model, CPU, Memory, Serial, etc):

`system_profiler SPHardwareDataType`

- 中文：显示硬件概述（型号、CPU、内存、串行等）：

`system_profiler SPHardwareDataType`

- EN (no matching Chinese example): Print the system serial number:

`system_profiler SPHardwareDataType|grep "Serial Number (system)" | awk '{ print $4 }'`

- 中文（无匹配英文示例）：打印系统序列号：

`system_profiler SPHardwareDataType|grep "Serial Number (system)" |awk '{print $4}'`
