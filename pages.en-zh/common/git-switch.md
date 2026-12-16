# git switch

## English introduction

> Switch between Git branches. Requires Git version 2.23+.
> See also `git checkout`.
> More information: <https://git-scm.com/docs/git-switch>.

## 中文介绍

> 切换 Git 分支。要求 Git 版本在 2.23 以上。
> 另请参阅 `git checkout`。
> 更多信息：<https://git-scm.com/docs/git-switch>.

## Command examples

- EN: Switch to an existing branch:

`git switch {{branch_name}}`

- 中文：切换到一个已有的分支：

`git switch {{分支名字}}`

- EN: Create a new branch and switch to it:

`git switch --create {{branch_name}}`

- 中文：创建并切换到一个新分支：

`git switch --create {{分支名字}}`

- EN: Create a new branch based on an existing commit and switch to it:

`git switch --create {{branch_name}} {{commit}}`

- 中文：创建并切换到基于某个提交的新分支：

`git switch --create {{分支名字}} {{指定提交}}`

- EN: Switch to the previous branch:

`git switch -`

- 中文：切换到之前的分支：

`git switch -`

- EN: Switch to a branch and update all submodules to match:

`git switch --recurse-submodules {{branch_name}}`

- 中文：切换到一个分支，并更新所有匹配的子模块：

`git switch --recurse-submodules {{分支名字}}`

- EN: Switch to a branch and automatically merge the current branch and any uncommitted changes into it:

`git switch --merge {{branch_name}}`

- 中文：切换到一个分支，并和当前分支以及暂未提交的修改进行三方合并：

`git switch --merge {{分支名字}}`
