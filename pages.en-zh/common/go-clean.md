# go clean

## English

> Remove object files and cached files.
> More information: <https://golang.org/cmd/go/#hdr-Remove_object_files_and_cached_files>.

- Print the remove commands instead of actually removing anything:

`go clean -n`

- Delete the build cache:

`go clean -cache`

- Delete all cached test results:

`go clean -testcache`

- Delete the module cache:

`go clean -modcache`

## 中文

> 移除目标文件和缓存文件。
> 更多信息：<https://golang.org/cmd/go/#hdr-Remove_object_files_and_cached_files>.

- 只打印移除命令，而不会真正移除任何东西：

`go clean -n`

- 删除编译缓存：

`go clean -cache`

- 删除所有测试结果缓存：

`go clean -testcache`

- 删除模块缓存：

`go clean -modcache`
