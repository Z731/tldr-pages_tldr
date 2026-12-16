# dumpsys

## English introduction

> Provide information about Android system services.
> This command can only be used through `adb shell`.
> More information: <https://developer.android.com/studio/command-line/dumpsys>.

## 中文介绍

> 提供关于 Android 系统服务的信息。
> 此命令只能通过 `adb shell` 使用。
> 更多信息：<https://developer.android.com/studio/command-line/dumpsys>.

## Command examples

- EN: Get diagnostic output for all system services:

`dumpsys`

- 中文：获取所有系统服务的诊断输出：

`dumpsys`

- EN: Get diagnostic output for a specific system service:

`dumpsys {{service}}`

- 中文：获取指定系统服务的诊断输出：

`dumpsys {{服务}}`

- EN: List all services `dumpsys` can give information about:

`dumpsys -l`

- 中文：列出 `dumpsys` 可以提供的所有服务信息：

`dumpsys -l`

- EN: List service-specific arguments for a service:

`dumpsys {{service}} -h`

- 中文：列出服务的指定服务参数：

`dumpsys {{服务}} -h`

- EN: Exclude a specific service from the diagnostic output:

`dumpsys --skip {{service}}`

- 中文：从诊断输出中排除指定服务：

`dumpsys --skip {{服务}}`

- EN: Specify a timeout period in seconds (defaults to 10s):

`dumpsys -t {{seconds}}`

- 中文：指定超时时间，以秒为单位（默认为 10s）：

`dumpsys -t {{秒数}}`
