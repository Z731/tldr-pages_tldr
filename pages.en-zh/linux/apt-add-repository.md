# apt-add-repository

## English

> Manages apt repository definitions.
> More information: <https://manpages.debian.org/latest/software-properties-common/apt-add-repository.1.html>.

- Add a new apt repository:

`apt-add-repository {{repository_spec}}`

- Remove an apt repository:

`apt-add-repository --remove {{repository_spec}}`

- Update the package cache after adding a repository:

`apt-add-repository --update {{repository_spec}}`

- Enable source packages:

`apt-add-repository --enable-source {{repository_spec}}`

## 中文

> 管理 apt 仓库。
> 更多信息：<https://manpages.debian.org/latest/software-properties-common/apt-add-repository.1.html>.

- 添加一个 apt 仓库：

`apt-add-repository {{repository_spec}}`

- 移除一个 apt 仓库：

`apt-add-repository --remove {{repository_spec}}`

- 添加一个 apt 仓库之后更新包缓存：

`apt-add-repository --update {{repository_spec}}`

- 开启源码包：

`apt-add-repository --enable-source {{repository_spec}}`
