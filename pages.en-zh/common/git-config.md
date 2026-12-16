# git config

## English introduction

> Manage custom configuration options for Git repositories.
> These configurations can be local (for the current repository) or global (for the current user).
> More information: <https://git-scm.com/docs/git-config>.

## 中文介绍

> 管理 Git 仓库的自定义设置项。
> 这些设置可以分为局部设置（只对当前仓库生效）和全局设置（对当前用户生效）。
> 更多信息：<https://git-scm.com/docs/git-config>.

## Command examples

- EN: List only local configuration entries (stored in `.git/config` in the current repository):

`git config --list --local`

- 中文：列出局部设置项（存储在当前仓库的 `.git/config`）：

`git config --list --local`

- EN: List only global configuration entries (stored in `~/.gitconfig`):

`git config --list --global`

- 中文：列出全局配置项（存储在 `~/.gitconfig`)：

`git config --list --global`

- EN: List only system configuration entries (stored in `/etc/gitconfig`), and show their file location:

`git config --list --system --show-origin`

- 中文：列出所有被修改过的配置项，包含局部的以及全局的：

`git config --list`

- EN: Get the value of a given configuration entry:

`git config alias.unstage`

- 中文：获取某个配置项的值：

`git config alias.unstage`

- EN: Set the global value of a given configuration entry:

`git config --global alias.unstage "reset HEAD --"`

- 中文：设置某个全局配置项：

`git config --global alias.unstage "reset HEAD --"`

- EN: Revert a global configuration entry to its default value:

`git config --global --unset alias.unstage`

- 中文：将某个全局配置项恢复为默认值：

`git config --global --unset alias.unstage`

- EN: Edit the Git configuration for the current repository in the default editor:

`git config --edit`

- 中文：使用默认编辑器修改本地设置：

`git config --edit`

- EN: Edit the global Git configuration in the default editor:

`git config --global --edit`

- 中文：使用默认编辑器修改全局设置：

`git config --global --edit`
