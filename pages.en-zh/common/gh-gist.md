# gh gist

## English introduction

> Work with GitHub Gists on the command-line.
> More information: <https://cli.github.com/manual/gh_gist>.

## 中文介绍

> 在命令行上使用 GitHub Gists.
> 更多信息：<https://cli.github.com/manual/gh_gist>.

## Command examples

- EN: Create a new Gist from a space-separated list of files:

`gh gist create {{path/to/files}}`

- 中文：从一个以空格分隔的文件列表中创建一个新的 Gist：

`gh gist create {{路径/文件}}`

- EN: Create a new Gist with a description:

`gh gist create {{path/to/file}} --desc "{{description}}"`

- 中文：创建一个带有描述的新 Gist：

`gh gist create {{文件名}} --desc "{{描述}}"`

- EN: Edit a Gist:

`gh gist edit {{id_or_url}}`

- 中文：编辑一个 Gist：

`gh gist edit {{id_或_url}}`

- EN: List Gists owned by the currently logged in user:

`gh gist list --limit {{int}}`

- 中文：列出当前登录用户所拥有的 Gist：

`gh gist list --limit {{int}}`

- EN: View a Gist in the default browser without rendering Markdown:

`gh gist view {{id_or_url}} --web --raw`

- 中文：在默认浏览器中查看 Gist，且不渲染 Markdown：

`gh gist view {{id_或_url}} --web --raw`
