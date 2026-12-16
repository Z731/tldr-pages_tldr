# pod

## English introduction

> Dependency manager for Swift and Objective-C Cocoa projects.
> More information: <https://guides.cocoapods.org/terminal/commands.html>.

## 中文介绍

> Swift 和 Objective-C Cocoa 项目的依赖关系管理。
> 更多信息：<https://guides.cocoapods.org/terminal/commands.html>.

## Command examples

- EN: Create a Podfile for the current project with the default contents:

`pod init`

- 中文：为当前项目初始化包含默认内容的 podfile：

`pod init`

- EN: Download and install all pods defined in the Podfile (that haven't been installed before):

`pod install`

- 中文：下载并安装 pod 文件中定义的所有 pod（以前未安装）：

`pod install`

- EN: List all available pods:

`pod list`

- 中文：列出所有可用的 pod：

`pod list`

- EN: Show the outdated pods (of those currently installed):

`pod outdated`

- 中文：显示过时的 pod（当前安装的 pod）：

`pod outdated`

- EN: Update all currently installed pods to their newest version:

`pod update`

- 中文：将当前安装的所有 pod 更新到其最新版本：

`pod update`

- EN: Update a specific (previously installed) pod to its newest version:

`pod update {{pod_name}}`

- 中文：将特定（以前安装的）pod 更新为其最新版本：

`pod update {{pod_名}}`

- EN: Remove CocoaPods from a Xcode project:

`pod deintegrate {{xcode_project}}`

- 中文：从 Xcode 项目中删除 CocoaPods：

`pod deintegrate {{xcode_项目}}`
