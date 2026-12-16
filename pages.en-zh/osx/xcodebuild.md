# xcodebuild

## English introduction

> Build Xcode projects.
> More information: <https://developer.apple.com/library/archive/technotes/tn2339/_index.html>.

## 中文介绍

> 构建 Xcode 项目。
> 更多信息：<https://developer.apple.com/library/archive/technotes/tn2339/_index.html>.

## Command examples

- EN: Build workspace:

`xcodebuild -workspace {{workspace_name.workspace}} -scheme {{scheme_name}} -configuration {{configuration_name}} clean build SYMROOT={{SYMROOT_path}}`

- 中文：构建工作区：

`xcodebuild -workspace {{工作区名.工作区}} -scheme {{主题名}} -configuration {{配置名}} clean build SYMROOT={{SYMROOT_路径}}`

- EN: Build project:

`xcodebuild -target {{target_name}} -configuration {{configuration_name}} clean build SYMROOT={{SYMROOT_path}}`

- 中文：构建项目：

`xcodebuild -target {{目标名}} -configuration {{配置名}} clean build SYMROOT={{SYMROOT_路径}}`

- EN: Show SDKs:

`xcodebuild -showsdks`

- 中文：显示 SDK：

`xcodebuild -showsdks`
