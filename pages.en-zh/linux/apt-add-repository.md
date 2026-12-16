# apt-add-repository

## English introduction

> Manages apt repository definitions.
> More information: <https://manpages.debian.org/latest/software-properties-common/apt-add-repository.1.html>.

## 中文介绍

> 管理 apt 仓库。
> 更多信息：<https://manpages.debian.org/latest/software-properties-common/apt-add-repository.1.html>.

## Command examples

- EN: Add a new apt repository:

`apt-add-repository {{repository_spec}}`

- 中文：添加一个 apt 仓库：

`apt-add-repository {{repository_spec}}`

- EN: Remove an apt repository:

`apt-add-repository --remove {{repository_spec}}`

- 中文：移除一个 apt 仓库：

`apt-add-repository --remove {{repository_spec}}`

- EN: Update the package cache after adding a repository:

`apt-add-repository --update {{repository_spec}}`

- 中文：添加一个 apt 仓库之后更新包缓存：

`apt-add-repository --update {{repository_spec}}`

- EN: Enable source packages:

`apt-add-repository --enable-source {{repository_spec}}`

- 中文：开启源码包：

`apt-add-repository --enable-source {{repository_spec}}`
