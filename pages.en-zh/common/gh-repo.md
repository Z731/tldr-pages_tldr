# gh repo

## English introduction

> Work with GitHub repositories on the command-line.
> More information: <https://cli.github.com/manual/gh_repo>.

## 中文介绍

> 在命令行上操作 GitHub 仓库。
> 更多信息：<https://cli.github.com/manual/gh_repo>.

## Command examples

- EN: Create a new repository (if the repository name is not set, the default name will be the name of the current directory):

`gh repo create {{name}}`

- 中文：创建一个新的仓库（如果没有设置仓库名称，默认将为当前目录的名称）：

`gh repo create {{名称}}`

- EN: Clone a repository:

`gh repo clone {{owner}}/{{repository}}`

- 中文：克隆一个仓库：

`gh repo clone {{拥有者}}/{{仓库}}`

- EN: Fork and clone a repository:

`gh repo fork {{owner}}/{{repository}} --clone`

- 中文：复刻并克隆一个仓库：

`gh repo fork {{拥有者}}/{{仓库}} --clone`

- EN: View a repository in the default web browser:

`gh repo view {{repository}} --web`

- 中文：在网络浏览器中查看仓库：

`gh repo view {{仓库}} --web`

- EN (no matching Chinese example): List repositories owned by a specific user or organization (if the owner is not set, the default owner will be the currently logged in user):

`gh repo list {{owner}}`

- EN (no matching Chinese example): List only non-forks repositories:

`gh repo list {{owner}} --non-forks`

- EN (no matching Chinese example): List repositories with a specific primary coding language:

`gh repo list {{owner}} --language {{language_name}}`
