# ant

## English introduction

> Apache Ant.
> Tool for building and managing Java-based projects.
> More information: <https://ant.apache.org>.

## 中文介绍

> Apache Ant。
> 用于构建和管理基于 Java 的项目的工具。
> 更多信息：<https://ant.apache.org>.

## Command examples

- EN: Build a project with default build file `build.xml`:

`ant`

- 中文：用默认的构建文件 `build.xml` 构建一个项目：

`ant`

- EN: Build a project using build file other than `build.xml`:

`ant -f {{buildfile.xml}}`

- 中文：使用 `build.xml` 以外的构建文件构建项目：

`ant -f {{构建文件.xml}}`

- EN: Print information on possible targets for this project:

`ant -p`

- 中文：打印该项目可能的目标信息：

`ant -p`

- EN: Print debugging information:

`ant -d`

- 中文：打印调试信息：

`ant -d`

- EN: Execute all targets that do not depend on fail target(s):

`ant -k`

- 中文：执行所有不依赖失败目标的目标：

`ant -k`
