# xctool

## English introduction

> Tool for building Xcode projects.
> More information: <https://github.com/facebook/xctool>.

## 中文介绍

> 用于构建 Xcode 项目的工具。
> 更多信息：<https://github.com/facebook/xctool>.

## Command examples

- EN: Build a single project without any workspace:

`xctool -project {{YourProject.xcodeproj}} -scheme {{YourScheme}} build`

- 中文：在没有任何工作区的情况下生成单个项目：

`xctool -project {{你的项目.名称}} -scheme {{方案}} build`

- EN: Build a project that is part of a workspace:

`xctool -workspace {{YourWorkspace.xcworkspace}} -scheme {{YourScheme}} build`

- 中文：构建属于工作区的项目：

`xctool -workspace {{你的工作区.名字}} -scheme {{方案}} build`

- EN: Clean, build and execute all the tests:

`xctool -workspace {{YourWorkspace.xcworkspace}} -scheme {{YourScheme}} clean build test`

- 中文：清理、构建和执行所有测试：

`xctool -workspace {{你的工作区.名字}} -scheme {{方案}} clean build test`
