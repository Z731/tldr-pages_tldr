# androguard

## English introduction

> Reverse engineering tool for Android applications. Written in Python.
> More information: <https://github.com/androguard/androguard>.

## 中文介绍

> 使用 python 编写的一款针对安卓应用的逆向工程工具。
> 更多信息：<https://github.com/androguard/androguard>.

## Command examples

- EN: Display Android app manifest:

`androguard axml {{path/to/app.apk}}`

- 中文：展示 Android manifest 清单文件：

`androguard axml {{路径/至/应用.apk}}`

- EN: Display app metadata (version and app ID):

`androguard apkid {{path/to/app.apk}}`

- 中文：展示 app 元数据（版本和 app ID）：

`androguard apkid {{路径/至/应用.apk}}`

- EN: Decompile Java code from an app:

`androguard decompile {{path/to/app.apk}} --output {{path/to/directory}}`

- 中文：反编译 Java 代码：

`androguard decompile {{路径/至/应用.apk}} --output {{路径/至/目录}}`
