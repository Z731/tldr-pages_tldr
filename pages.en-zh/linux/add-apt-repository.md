# add-apt-repository

## English

> Manages apt repository definitions.
> More information: <https://manned.org/apt-add-repository>.

- Add a new apt repository:

`add-apt-repository {{repository_spec}}`

- Remove an apt repository:

`add-apt-repository --remove {{repository_spec}}`

- Update the package cache after adding a repository:

`add-apt-repository --update {{repository_spec}}`

- Allow source packages to be downloaded from the repository:

`add-apt-repository --enable-source {{repository_spec}}`

## 中文

> apt 仓库管理。
> 更多信息：<https://manned.org/apt-add-repository>.

- 添加一个新的 apt 仓库：

`add-apt-repository {{指定仓库}}`

- 移除一个 apt 仓库：

`add-apt-repository --remove {{指定仓库}}`

- 添加一个仓库并更新缓存：

`add-apt-repository --update {{指定仓库}}`

- 允许从指定仓库下载源码：

`add-apt-repository --enable-source {{指定仓库}}`
