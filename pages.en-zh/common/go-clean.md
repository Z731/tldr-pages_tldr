# go clean

## English introduction

> Remove object files and cached files.
> More information: <https://golang.org/cmd/go/#hdr-Remove_object_files_and_cached_files>.

## 中文介绍

> 移除目标文件和缓存文件。
> 更多信息：<https://golang.org/cmd/go/#hdr-Remove_object_files_and_cached_files>.

## Command examples

- EN: Print the remove commands instead of actually removing anything:

`go clean -n`

- 中文：只打印移除命令，而不会真正移除任何东西：

`go clean -n`

- EN: Delete the build cache:

`go clean -cache`

- 中文：删除编译缓存：

`go clean -cache`

- EN: Delete all cached test results:

`go clean -testcache`

- 中文：删除所有测试结果缓存：

`go clean -testcache`

- EN: Delete the module cache:

`go clean -modcache`

- 中文：删除模块缓存：

`go clean -modcache`
