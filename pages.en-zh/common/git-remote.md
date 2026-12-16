# git remote

## English

> Manage set of tracked repositories ("remotes").
> More information: <https://git-scm.com/docs/git-remote>.

- Show a list of existing remotes, their names and URL:

`git remote -v`

- Show information about a remote:

`git remote show {{remote_name}}`

- Add a remote:

`git remote add {{remote_name}} {{remote_url}}`

- Change the URL of a remote (use `--add` to keep the existing URL):

`git remote set-url {{remote_name}} {{new_url}}`

- Show the URL of a remote:

`git remote get-url {{remote_name}}`

- Remove a remote:

`git remote remove {{remote_name}}`

- Rename a remote:

`git remote rename {{old_name}} {{new_name}}`

## 中文

> 管理跟踪的远程仓库（remotes）。
> 更多信息：<https://git-scm.com/docs/git-remote>.

- 列出已经存在的远程仓库，包括它们的名字和 URL：

`git remote -v`

- 查看某个远程仓库的信息：

`git remote show {{远程仓库名字}}`

- 添加远程仓库：

`git remote add {{远程仓库名字}} {{远程仓库 URL}}`

- 更改远程仓库地址链接（使用 `--add` 选项不会移除现有的 URL）：

`git remote set-url {{远程仓库名字}} {{新 URL}}`

- 移除远程仓库：

`git remote remove {{远程仓库名字}}`

- 重命名远程仓库：

`git remote rename {{旧名字}} {{新名字}}`
