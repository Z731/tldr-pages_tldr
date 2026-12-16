# git pull

## English introduction

> Fetch branch from a remote repository and merge it to local repository.
> More information: <https://git-scm.com/docs/git-pull>.

## 中文介绍

> 从远程代码库拉取分支，并将其合并到本地代码库。
> 更多信息：<https://git-scm.com/docs/git-pull>.

## Command examples

- EN: Download changes from default remote repository and merge it:

`git pull`

- 中文：从默认的远程分支中拉取代码并执行合并：

`git pull`

- EN: Download changes from default remote repository and use fast-forward:

`git pull --rebase`

- 中文：使用快进功能（快进到含义为：先清空暂存区，再执行合并，最后恢复暂存区），从默认的远程分支拉取代码并执行合并：

`git pull --rebase`

- EN: Download changes from given remote repository and branch, then merge them into HEAD:

`git pull {{remote_name}} {{branch}}`

- 中文：从给定的分支中拉取代码，并执行合并到对应分支：

`git pull {{远程分支名}} {{本地分支名}}`
