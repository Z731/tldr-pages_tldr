# scoop bucket

## English introduction

> Manage buckets: Git repositories containing files which describe how scoop installs applications.
> If Scoop doesn't know where the bucket is located its repository location must be specified.
> More information: <https://github.com/lukesampson/scoop/wiki/Buckets>.

## 中文介绍

> 管理 bucket: 包含描述 scoop 应如何安装应用程序的文件的 Git 存储库。
> 如果 Scoop 不知道 bucket 在哪里，则必须指定其存储库位置。
> 更多信息：<https://github.com/lukesampson/scoop/wiki/Buckets>.

## Command examples

- EN: List all buckets currently in use:

`scoop bucket list`

- 中文：列出所有正在使用的 bucket：

`scoop bucket list`

- EN: List all known buckets:

`scoop bucket known`

- 中文：列出所有已知 bucket：

`scoop bucket known`

- EN: Add a known bucket by its name:

`scoop bucket add {{name}}`

- 中文：按名称添加一个已知 bucket：

`scoop bucket add {{名称}}`

- EN: Add an unknown bucket by its name and Git repository URL:

`scoop bucket add {{name}} {{https://example.com/repository.git}}`

- 中文：通过名称和 Git 存储库 URL 添加未知 bucket：

`scoop bucket add {{名称}} {{https://example.com/repository.git}}`

- EN: Remove a bucket by its name:

`scoop bucket rm {{name}}`

- 中文：按名称删除 bucket：

`scoop bucket rm {{名称}}`
