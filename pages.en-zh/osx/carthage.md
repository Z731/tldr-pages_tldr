# carthage

## English introduction

> A dependency management tool for Cocoa applications.
> More information: <https://github.com/Carthage/Carthage>.

## 中文介绍

> Cocoa 应用程序的依赖性管理工具。
> 更多信息：<https://github.com/Carthage/Carthage>.

## Command examples

- EN: Download the latest version of all dependencies mentioned in Cartfile, and build them:

`carthage update`

- 中文：下载 Cartfile 中提到的所有依赖项的最新版本，并编译它们：

`carthage update`

- EN: Update dependencies, but only build for iOS:

`carthage update --platform ios`

- 中文：仅针对 IOS 平台，升级依赖文件：

`carthage update --platform ios`

- EN: Update dependencies, but don't build any of them:

`carthage update --no-build`

- 中文：仅更新依赖，但不编译它们：

`carthage update --no-build`

- EN: Download and rebuild the current version of dependencies (without updating them):

`carthage bootstrap`

- 中文：下载并重新生成依赖项的当前版本（不更新它们）：

`carthage bootstrap`

- EN: Rebuild a specific dependency:

`carthage build {{dependency}}`

- 中文：重新编译特定依赖项：

`carthage build {{依赖包}}`
