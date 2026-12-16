# sysctl

## English introduction

> Access kernel state information.
> More information: <https://ss64.com/osx/sysctl.html>.

## 中文介绍

> 访问内核状态信息。
> 更多信息：<https://ss64.com/osx/sysctl.html>.

## Command examples

- EN: Show all available variables and their values:

`sysctl -a`

- 中文：显示所有可用变量及其值：

`sysctl -a`

- EN: Show Apple model identifier:

`sysctl -n hw.model`

- 中文：显示 Apple 型号标识符：

`sysctl -n hw.model`

- EN: Show CPU model:

`sysctl -n machdep.cpu.brand_string`

- 中文：显示 CPU 模型：

`sysctl -n machdep.cpu.brand_string`

- EN: Show available CPU features (MMX, SSE, SSE2, SSE3, AES, etc):

`sysctl -n machdep.cpu.features`

- 中文：显示可用的 CPU 功能（MMX, SSE, SSE2, SSE3, AES, 等）：

`sysctl -n machdep.cpu.features`

- EN: Set a changeable kernel state variable:

`sysctl -w {{section.tunable}}={{value}}`

- 中文：设置一个可更改的内核状态变量：

`sysctl -w {{部分。可修改的变量}}={{值}}`
