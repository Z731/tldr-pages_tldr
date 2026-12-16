# stat

## English introduction

> Display file status.
> More information: <https://ss64.com/osx/stat.html>.

## 中文介绍

> 显示文件状态。
> 更多信息：<https://ss64.com/osx/stat.html>.

## Command examples

- EN: Show file properties such as size, permissions, creation and access dates among others:

`stat {{path/to/file}}`

- 中文：显示文件属性，如大小、权限、创建和访问日期等：

`stat {{文件}}`

- EN: Same as above but verbose (more similar to Linux's `stat`):

`stat -x {{path/to/file}}`

- 中文：与上面相同，但更详细（更类似于 Linux 的 `stat`）：

`stat -x {{文件}}`

- EN: Show only octal file permissions:

`stat -f %Mp%Lp {{path/to/file}}`

- 中文：只显示文件权限：

`stat -f %Mp%Lp {{文件}}`

- EN: Show owner and group of the file:

`stat -f "%Su %Sg" {{path/to/file}}`

- 中文：显示文件的所有者和所属组：

`stat -f "%Su %Sg" {{文件}}`

- EN: Show the size of the file in bytes:

`stat -f "%z %N" {{path/to/file}}`

- 中文：以字节为单位显示文件的大小：

`stat -f "%z %N" {{文件}}`
