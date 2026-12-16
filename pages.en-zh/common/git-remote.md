# git remote

## English introduction

> Manage set of tracked repositories ("remotes").
> More information: <https://git-scm.com/docs/git-remote>.

## 中文介绍

> 管理跟踪的远程仓库（remotes）。
> 更多信息：<https://git-scm.com/docs/git-remote>.

## Command examples

- EN: Show a list of existing remotes, their names and URL:

`git remote -v`

- 中文：列出已经存在的远程仓库，包括它们的名字和 URL：

`git remote -v`

- EN: Show information about a remote:

`git remote show {{remote_name}}`

- 中文：查看某个远程仓库的信息：

`git remote show {{远程仓库名字}}`

- EN: Add a remote:

`git remote add {{remote_name}} {{remote_url}}`

- 中文：添加远程仓库：

`git remote add {{远程仓库名字}} {{远程仓库 URL}}`

- EN: Change the URL of a remote (use `--add` to keep the existing URL):

`git remote set-url {{remote_name}} {{new_url}}`

- 中文：更改远程仓库地址链接（使用 `--add` 选项不会移除现有的 URL）：

`git remote set-url {{远程仓库名字}} {{新 URL}}`

- EN (no matching Chinese example): Show the URL of a remote:

`git remote get-url {{remote_name}}`

- EN: Remove a remote:

`git remote remove {{remote_name}}`

- 中文：移除远程仓库：

`git remote remove {{远程仓库名字}}`

- EN: Rename a remote:

`git remote rename {{old_name}} {{new_name}}`

- 中文：重命名远程仓库：

`git remote rename {{旧名字}} {{新名字}}`
