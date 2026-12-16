# git clone

## English introduction

> Clone an existing repository.
> More information: <https://git-scm.com/docs/git-clone>.

## 中文介绍

> 克隆现有的代码库。
> 更多信息：<https://git-scm.com/docs/git-clone>.

## Command examples

- EN: Clone an existing repository:

`git clone {{remote_repository_location}}`

- 中文：克隆一个现有的代码库：

`git clone {{远程代码库地址}}`

- EN: Clone an existing repository into a specific directory:

`git clone {{remote_repository_location}} {{path/to/directory}}`

- 中文：克隆一个现有的代码库到指定文件夹：

`git clone {{远程代码库地址}} {{路径/到/文件夹}}`

- EN: Clone an existing repository and its submodules:

`git clone --recursive {{remote_repository_location}}`

- 中文：克隆一个现有的代码库和它的子模块：

`git clone --recursive {{远程代码库地址}}`

- EN: Clone a local repository:

`git clone -l {{path/to/local/repository}}`

- 中文：克隆一个本地的代码库：

`git clone -l {{路径/到/本地/代码库名}}`

- EN: Clone quietly:

`git clone -q {{remote_repository_location}}`

- 中文：静默克隆，不打印任何日志：

`git clone -q {{远程代码库地址}}`

- EN: Clone an existing repository only fetching the 10 most recent commits on the default branch (useful to save time):

`git clone --depth {{10}} {{remote_repository_location}}`

- 中文：克隆一个现有的代码库，只获取默认分支上10个最新的提交（对节省时间很有用）：

`git clone --depth {{10}} {{远程代码库地址}}`

- EN: Clone an existing repository only fetching a specific branch:

`git clone --branch {{name}} --single-branch {{remote_repository_location}}`

- 中文：克隆一个现有的、特定远程分支的代码库：

`git clone --branch {{分支名称}} --single-branch {{远程代码库地址}}`

- EN: Clone an existing repository using a specific SSH command:

`git clone --config core.sshCommand="{{ssh -i path/to/private_ssh_key}}" {{remote_repository_location}}`

- 中文：使用 SSH 命令克隆一个现有的代码库：

`git clone --config core.sshCommand="{{ssh -i 路径/到/ssh_私钥}}" {{远程代码库地址}}`
