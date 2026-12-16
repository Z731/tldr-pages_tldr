# gh repo

## English

> Work with GitHub repositories on the command-line.
> More information: <https://cli.github.com/manual/gh_repo>.

- Create a new repository (if the repository name is not set, the default name will be the name of the current directory):

`gh repo create {{name}}`

- Clone a repository:

`gh repo clone {{owner}}/{{repository}}`

- Fork and clone a repository:

`gh repo fork {{owner}}/{{repository}} --clone`

- View a repository in the default web browser:

`gh repo view {{repository}} --web`

- List repositories owned by a specific user or organization (if the owner is not set, the default owner will be the currently logged in user):

`gh repo list {{owner}}`

- List only non-forks repositories:

`gh repo list {{owner}} --non-forks`

- List repositories with a specific primary coding language:

`gh repo list {{owner}} --language {{language_name}}`

## 中文

> 在命令行上操作 GitHub 仓库。
> 更多信息：<https://cli.github.com/manual/gh_repo>.

- 创建一个新的仓库（如果没有设置仓库名称，默认将为当前目录的名称）：

`gh repo create {{名称}}`

- 克隆一个仓库：

`gh repo clone {{拥有者}}/{{仓库}}`

- 复刻并克隆一个仓库：

`gh repo fork {{拥有者}}/{{仓库}} --clone`

- 在网络浏览器中查看仓库：

`gh repo view {{仓库}} --web`
