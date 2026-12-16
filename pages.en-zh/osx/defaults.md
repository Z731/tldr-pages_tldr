# defaults

## English introduction

> Read and write macOS user configuration for applications.
> More information: <https://ss64.com/osx/defaults.html>.

## 中文介绍

> 读取和写入 macOS 应用程序的用户配置。
> 更多信息：<https://ss64.com/osx/defaults.html>.

## Command examples

- EN (no matching Chinese example): Read system defaults for an application option:

`defaults read "{{application}}" "{{option}}"`

- 中文（无匹配英文示例）：读取应用程序选项的系统默认值：

`defaults read {{应用名}} {{选项}}`

- EN: Read default values for an application option:

`defaults read -app "{{application}}" "{{option}}"`

- 中文：读取应用程序选项的默认值：

`defaults read -app {{应用名}} {{选项}}`

- EN (no matching Chinese example): Search for a keyword in domain names, keys, and values:

`defaults find "{{keyword}}"`

- EN: Write the default value of an application option:

`defaults write "{{application}}" "{{option}}" {{-type}} {{value}}`

- 中文：写入应用程序选项的默认值：

`defaults write {{应用名}} {{选项}} {{- 类型}} {{值}}`

- EN: Speed up Mission Control animations:

`defaults write com.apple.Dock expose-animation-duration -float 0.1`

- 中文：加速任务控制界面弹出动画（时间设置为 0.1）：

`defaults write com.apple.Dock expose-animation-duration -float 0.1`

- EN: Delete all defaults of an application:

`defaults delete "{{application}}"`

- 中文：删除应用程序的所有默认值：

`defaults delete {{应用名}}`
